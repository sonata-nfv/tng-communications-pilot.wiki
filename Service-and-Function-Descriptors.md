This wiki page holds the relevant information about the service and the function descriptors forming the Communications pilot.

This pilot is formed by one network service composed of 5 functions. Therefore, there is one NSD and 5 VNFDs inside this repository. 

**NSD** 

The service descriptor declares the 5 VNF composing it declarations and the SSM.

**VNFD**

The descriptors include information about the images used as a base for the VNF and about the hardware requirements for each of them. Besides, every VNF requiring an FSM has a function manager declared.

Hardware requirements for each VNF:

| VNF | CPU | Memory | RAM |
| --- | --- | --- | --- | 
| rp-vnf | 1 | 20 | 2 |
| wac-vnf | 2 | 40 | 4 |
| bs-vnf | 2 | 40 | 4 |
| ds-vnf | 1 | 20 | 2 |
| ms-vnf | 2 | 40 | 4 |
