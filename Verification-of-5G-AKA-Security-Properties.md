## User Equipment
**TS 33.501 Sec 5.1.2 -** *Serving network authentication: The UE shall authenticate the serving network identifier through implicit key authentication*

![Realized execution of 5G AKA from the UEs point of view with an additional key confirmation round](https://github.com/rsjahnige/cmsc492_protocolAnalysis/blob/master/UE_shape.png)

Previous work done by Rellstab [6] has identified that many security properties are only satisfied after an additional key confirmation round. We agree with this analysis, although to our understanding, based on the security property mentioned above, this behavior is intended. Our initial model of the protocol indicated that the UE and HN were not agreeing upon the same serving network. So, to confirm serving network authentication from the UEs point of view, we added an additional key confirmation round in which the SN generates a random nonce, encrypts it under the session key, K<sub>SEAF</sub>, and sends this message to the UE. By analyzing the realized visualization produced by CPSA in figure 6 we were able to verify that the UE can successfully authenticate the serving network identifier. We came to this conclusion by comparing the serving network name of the SN with the serving network name of the SN that the UE believes it's communicating with. Note that the code associated with this visualization indicates that both the ServingNetwork and UserEquip strands map the serving network name to SN, confirming authentication of the SN by the UE. As previously mentioned, the UE could not authenticate the SN before including the additional key confirmation round, which suggests that serving network authentication is achieved by the implicit agreement on the session key, K<sub>SEAF</sub>.

## Serving Network
**TS 33.501 Sec 5.1.2 -** *UE authorization: The serving network shall authorize the UE through the subscription profile obtained from the home network. UE authorization is based on the authenticated SUPI.*



