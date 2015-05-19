# Build Farm

# Performance Test
run DBT-1
server configuration
network topology

# Servers
There are 15 servers, 1 servers assigned to build and evaluation terminal, 3 servers assigned as run benchmark,  1 assigned as GTM node, 10 assign as Datanode and Coordinator nodes and gtm proxy, here is detail list:

  label                          ip                    cpu            ram                             os                                             role

Everest                 172.16.30.11            8             16G                         CentOS6.6                    build and evaluation terminal

K2                        172.16.30.12            8             24G                         CentOS6.6                    benchmark workload

Kangchen             172.16.30.13            8             24G                         CentOS6.6                    benchmark workload

Lhotse                  172.16.30.14            8             24G                         CentOS6.6                    benchmark workload

Makalu                 172.16.30.15            8             24G                         CentOS6.6                    GTM

Chooyu                172.16.30.16            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Dhaula                 172.16.30.17            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Manaslu               172.16.30.18            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Nanga                  172.16.30.29            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Annapurna           172.16.30.20            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Gasher                 172.16.30.21            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

BroadPeak            172.16.30.22            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Shishap                172.16.30.23            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Kibo                     172.16.30.24            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy

Vinson                 172.16.30.25            8             24G                         CentOS6.6                    coordinator+datanode+gtm_proxy
