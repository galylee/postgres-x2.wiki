### Query Processing
_**exec_mpp_query**_

When QE receives the plan dispatched from QD, it calls exec_mpp_query to handle it. Normally, a query need to go through the process of parse/analysis/rewrite/plan/execution/return result, but because the query had already been planned at QD, so it deserialize the query execution plan from QD, and excutes it, finnally it returns the result back to QD.
 
```C
/*
 * exec_mpp_query
 *
 * Called in a qExec process to read and execute a query plan sent by
 * cdbdisp_dispatchPlan().
 *
 * Caller may supply either a Query (representing utility command) or
 * a PlannedStmt (representing a planned DML command), but not both.
 */
exec_mpp_query
{
    Assert(Gp_role == GP_ROLE_EXECUTE);

    start_xact_command();
	
    /*
     * Deserialize the slice table, if there is one, and set up the local slice.
     */
    sliceTable = (SliceTable *) deserializeNode(serializedSliceInfo);
	
    /*
     * Deserialize the query execution plan (a PlannedStmt node), if there is one.
     */    
    plan = (PlannedStmt *) deserializeNode(serializedPlantree,serializedPlantreelen);
	
    /*
     * Create unnamed portal to run the query or queries in. If there
     * already is one, silently drop it.
     */
    portal = CreatePortal("", true, true);
	
    /* 
    * Start the portal.  No parameters here.
    */
    PortalStart(portal, paramLI, InvalidSnapshot,seqServerHost, seqServerPort);

    /*
    * Now we can create the destination receiver object.
    */
    receiver = CreateDestReceiver(dest, portal);					

    /*
     * Run the portal to completion, and then drop it (and the receiver).
     */
    (void) PortalRun();
		
    (*receiver->rDestroy) (receiver);

    PortalDrop(portal, false);

    finish_xact_command();
		
}
```

### Initialization
_**PortalStart**_

Before the execution, the executor needs to do some initialization work. One of the noticable work is to setup the inter connect between segements for data transfer between them. 

```C
PortalStart
	ExecutorStart(queryDesc, eflags);	
	{	
		if (Gp_role == GP_ROLE_EXECUTE)
		{
			for (i=1; i <= queryDesc->plannedstmt->nMotionNodes; i++)
			{
				InitMotionLayerNode(estate->motionlayer_context, i);
			}
			
			SetupInterconnect(estate);
		}		
		/*
		 * Initialize the plan state tree
		 */
		InitPlan(queryDesc, eflags);
	}

```
EState is used to store the information about execution. The slices table and interconnection information are stored here.

```C
typedef struct EState
{
         ......
	/* Additions for MPP plan slicing. */
	struct SliceTable *es_sliceTable;

	void	   *motionlayer_context;  /* Motion Layer state */
	struct ChunkTransportState *interconnect_context; /* Interconnect state */
        ......

}
```
A distributed plan is divided into slices, a slice is an indepente executable portion of plan, each motion node create two slices. All of the slice in a plan are store in a slice table. Each slice has its index number and gang, which is the excuting nodes of the slice

```C
typedef struct Slice
{
	NodeTag type;

	/*
	 * The index in the global slice table of this
	 * slice.  The root slice of the main plan is
	 * always 0. Slices that have senders at their
	 * local root have a sliceIndex equal to the
	 * motionID of their sender Motion.
	 *
	 * Undefined slices should have this set to
	 * -1.
	 */
	int sliceIndex;

	/*
	 * The root slice of the slice tree of which
	 * this slice is a part.
	 */
	int rootIndex;

	/*
	 * the index of parent in global slice table (origin 0)
	 * or -1 if this is root slice.
	 */
	int parentIndex;

	/*
	 * An integer list of indices in the global slice
	 * table (origin  0) of the child slices of
	 * this slice, or -1 if this is a leaf slice.
	 * A child slice corresponds to a receiving
	 * motion in this slice.
	 */
	List *children;

	struct Gang *primaryGang;

	/*
	 * A list of CDBProcess nodes corresponding to
	 * the worker processes allocated to implement
	 * this plan slice.
	 *
          */
	List *primaryProcesses;
} Slice;
```

```C
typedef struct MotionNodeEntry
{
	/*
	 * First value in entry has to be the key value.  The key is the motion
	 * node ID.
	 */
	int16           motion_node_id;


	/*
	 * Our route-based array of htup_fifos, for the case where we are a merge receive.
	 */
	ChunkSorterEntry *ready_tuple_lists;

	/* The description of tuples that this motion node will be exchanging. */
	TupleDesc       tuple_desc;

	/*
	 * If preserve_order is false, this is used to hold completed tuples that
	 * have not yet been consumed.  If preserve_order is true, this is NULL.
	 */
	htup_fifo       ready_tuples;
}
```

The connections of between motion peers are store in the ChunkTransportStateEntry.
```C
typedef struct ChunkTransportStateEntry
{

    /* Connection array: first the primaries, then the mirrors (if needed) */
    MotionConn *conns;

    /* slice table entries */
    struct Slice   *sendSlice;
    struct Slice   *recvSlice;

} ChunkTransportStateEntry;

```

_**SetupTCPInterconnect**_

Before the exeuction, the interconnect needs to setup the outoing and incoming connections. Greenplum supports both TCP and UDP connections.

```C
      |--SetupTCPInterconnect()
         {
            /* Initiate outgoing connections. */
            sendingChunkTransportState = startOutgoingConnections();

	   /* now we'll do some setup for each of our Receiving Motion Nodes. */
           foreach(cell, mySlice->children)
           {
                 aSlice = (Slice *) list_nth();

                 |--createChunkTransportState();
                    {
                        pEntry = &transportStates->states[motNodeID - 1];

                         	for (i = 0; i < pEntry->numConns; i++)
                         {
                            MotionConn *conn = &pEntry->conns[i];

                            /* Initialize MotionConn entry. */
                            conn->state = mcsNull;
                            conn->sockfd = -1;
                          }
                    }
           }
        }

```

### Query Execution
_**PortalRun**_

The actual execution of the plan is in PortalRun, a simple query is dispatched to ExecutePlan, but the DDL commands is dispatched to PortalRunUtility. 

```C		
PortalRun
   switch (portal->strategy)
   {
      case PORTAL_ONE_SELECT:
            |--(void) PortalRunSelect(portal, true, count, dest);
            |--|--ExecutorRun()
            |--|--|--ExecutePlan()
      case PORTAL_MULTI_QUERY:
             /* Execute multi queries or non-SELECT-like queries*/
            |--PortalRunMulti(portal, isTopLevel, dest, altdest, completionTag);
            |--|--PortalRunUtility(portal, stmt, isTopLevel, altdest, NULL);
                  /* process utility functions (create, destroy, etc..) */
   }
				   
```

_**ExecutePlan**_

Postgres Executor uses a demand-pull pipeline mechanism to process the whole plan tree. ExecProcNode pull one tuple from the top node in the plan, which recruisively execute its child nodes in the plan. 

```C
   ExecutePlan()	
   {
         /*
          * Process BEFORE EACH STATEMENT triggers
          */
         .......		
         
         /*
          * Loop until we've processed the proper number of tuples from the plan.
          */
         for (;;)
         {
              planSlot = ExecProcNode(planstate);
   
              /*
              * Based on the operation, a tuple is either              
              * returned it to the user (SELECT) or inserted, deleted, or updated.
              */
              switch (operation)
              {
                    case CMD_SELECT:
        	             ExecSelect(slot, dest, estate);
        	             result = slot;
                    break;
                    .......
              }
          }

         /*
          * Process AFTER EACH STATEMENT triggers
          */
         ......

    }
```
ExecProcNode call different node handler according to its node type. 

```C
     /* Execute the given node to return a(nother) tuple. */
     |--ExecProcNode()
        {
	   switch (nodeTag(node))
	   {
                 /*
                  * scan nodes
                  */
                  case T_IndexScanState:
                         result = ExecIndexScan((IndexScanState *) node);
                         break;
                 /*
                  * join nodes
                  */
                 case T_NestLoopState:
                         result = ExecNestLoop((NestLoopState *) node);
                         break;
                 ....

                 /*
                 * shareinput nodes
                 */
                 case T_ShareInputScanState:
                         result = ExecShareInputScan((ShareInputScanState *) node);
                         break;
                 /*
                  * materialization nodes
                  */
                 case T_SortState:
                         result = ExecSort((SortState *) node);
                         break;
                 case T_MotionState:
                         result = ExecMotion((MotionState *) node);
                         break;
                 ....
           }
        }
```
For a NestLoop, it gets one tuple from outer node and then get another tuple from inner node, if two tuple satisfies qualification, it returns the joinned tuple. 

```C
   src/backend/executor/nodeNestloop.c
   |--ExecNestLoop()
     {
	/*
	 * Ok, everything is setup for the join so now loop until we return a
	 * qualifying join tuple.
	 */
	
	for (;;)
	{
                /*
                 * If we don't have an outer tuple, get the next one and reset the
                 * inner scan.
                 */
                  outerTupleSlot = ExecProcNode(outerPlan);

                /*
                 * we have an outerTuple, try to get the next inner tuple.
                 */
                 innerTupleSlot = ExecProcNode(innerPlan);
                
                /*
                 * at this point we have a new pair of inner and outer tuples so we
                 * test the inner and outer tuples to see if they satisfy the node's
                 * qualification.                 
                 *
                 */

                 if (ExecQual(joinqual, econtext, node->nl_qualResultForNull))
                 {

                     /*
                      * qualification was satisfied so we project and return the
                      * slot containing the result tuple using ExecProject().
                      */
                      return ExecProject(node->js.ps.ps_ProjInfo, NULL);
		}
          }
      }
```
For a scan node, it calls the access method according its access method type.

```C

   /*
    *   Scans the relation using the 'access method' indicated and
    *	returns the next qualifying tuple
    */

   |--ExecScan()
      {
          /*
           * get a tuple from the access method loop until we obtain a tuple which
           * passes the qualification.
           */
           for (;;)
           {
                slot = (*accessMtd) (node);
                /*
                 * check that the current tuple satisfies the qual-clause
                 */
                if (!qual || ExecQual(qual, econtext, false))
                {
                      /*
                       * Found a satisfactory scan tuple.
                       */
                       return slot;
                }
            }
       }

```
_**ExecMotion**_
```C
   src/backend/executor/nodeMotion.c
   |--ExecMotion()
      {
           /*
            * at the top here we basically decide: -- SENDER vs. RECEIVER and --
            * SORTED vs. UNSORTED
            */
           if (node->mstype == MOTIONSTATE_RECV)
           {
               if (motion->sendSorted)
               {
                  if (gp_enable_motion_mk_sort)
                      tuple = execMotionSortedReceiver_mk(node);
                  else
                      tuple = execMotionSortedReceiver(node);
               }  else
                      tuple = execMotionUnsortedReceiver(node);
           } 
           else if(node->mstype == MOTIONSTATE_SEND)
           {
                return execMotionSender(node);
           }
       }
```

```C
    src/backend/executor/nodeMotion.c
    |--execMotionUnsortedReceiver()
    |--|--RecvTupleFrom()
          {
             pMNEntry = getMotionNodeEntry(mlStates, motNodeID, "RecvTupleFrom");

             processIncomingChunks();

             *tup_i = htfifo_gettuple(pMNEntry->ready_tuples);
          }
```
### Send the result back

_**CreateDestReceiver**_
```C						
CreateDestReceiver
	switch (dest)
	{
		case DestRemote:
		case DestRemoteExecute:
			return printtup_create_DR(dest, portal);	
	}
```

_**printtup_create_DR**_
```C	
printtup_create_DR
	self->pub.receiveSlot = printtup_20;
	self->pub.rStartup = printtup_startup;
	self->pub.rShutdown = printtup_shutdown;
	self->pub.rDestroy = printtup_destroy;	
```

_**printtup_startup**_
```C	
printtup_startup
	pq_puttextmessage('P', portalName);
	SendRowDescriptionMessage();
```
_**printtup_20**_
```C	
printtup_20
	pq_beginmessage(&buf, 'D');
	pq_sendcountedtext(&buf, outputstr, strlen(outputstr), true);
	pq_endmessage(&buf);
