## User Equipment
**TS 33.501 Sec 5.1.2 -** *Serving network authentication: The UE shall authenticate the serving network identifier through implicit key authentication*

![Realized execution of 5G AKA from the UEs point of view with an additional key confirmation round](https://github.com/rsjahnige/cmsc492_protocolAnalysis/blob/master/UE_shape.png)

Previous work done by Rellstab [6] has identified that many security properties are only satisfied after an additional key confirmation round. We agree with this analysis, although to our understanding, based on the security property mentioned above, this behavior is intended. Our initial model of the protocol indicated that the UE and HN were not agreeing upon the same serving network. So, to confirm serving network authentication from the UEs point of view, we added an additional key confirmation round in which the SN generates a random nonce, encrypts it under the session key, K<sub>SEAF</sub>, and sends this message to the UE. By analyzing the realized visualization produced by CPSA we were able to verify that the UE can successfully authenticate the serving network identifier. We came to this conclusion by comparing the serving network name of the SN with the serving network name of the SN that the UE believes it's communicating with. Note that the code associated with this visualization indicates that both the ServingNetwork and UserEquip strands map the serving network name to SN, confirming authentication of the SN by the UE. As previously mentioned, the UE could not authenticate the SN before including the additional key confirmation round, which suggests that serving network authentication is achieved by the implicit agreement on the session key, K<sub>SEAF</sub>.

## Serving Network
**TS 33.501 Sec 5.1.2 -** *UE authorization: The serving network shall authorize the UE through the subscription profile obtained from the home network. UE authorization is based on the authenticated SUPI.*

![Realized execution of 5G AKA from the SNs point of view](https://github.com/rsjahnige/cmsc492_protocolAnalysis/blob/master/SN_shape.png)

To confirm UE authorization we defined a skeleton from the serving networks point of view and analyzed each realized visualization by verifying that each strand agreed upon the same SUPI. To our understanding, this security property is to ensure that the SN is able to authenticate the UE based on the successful authentication of the UE by the HN. By examining the output produced by CPSA we were able to identify that 5G AKA can only complete if the SN is able to authenticate both the UE and HN. We came to this conclusion because all realized visualizations agree upon the same identity names (i.e. UE, SN, HN) for each strand as we can see in the associated code in. Also, note that the SUPI in each strand all map to the same value. This is because each UE has a unique SUPI, so authentication of the UE by the HN is sufficient for the SN to authorize the UE based on the authenticated SUPI the HN has sent it. 

## Home Network
**TS 33.501 Sec 5.1.2 -** *Serving network authorization by the home network: Assurance shall be provided to the UE that it is connected to a serving network that is authorized by the home network to provide services to the UE. This authorization is 'implicit' in the sense that it is implied by a successful authentication and key agreement run.*


