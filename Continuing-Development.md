# How to Improve the SAS
Once the SAS is at a stable release, some comments on how to improve current processes as well as functions will be provided. Of course the direction of development shall go in the way of Dr. Dietrich or whoever else is an "owner" of this, but some insight from the architects of the project may be of use.

## WinnForum Specifications
Some aspects of the WinnForum Technical Specifications were not utilized in this creation of SASv1.0 [1].

#### SAS Discovery Procedure
Section 8.1 of [1] mentions how the SAS server is publicly listed on DNS servers. The WinnForum appears to suggest to have a URL in which the SAS server may be publicly reached. Placing the SAS Server on a public server, that is reachable without remote logging into the VT/CORENET sever, would be an advancement in providing an "open-source" SAS.

#### SAS - CORENET Authentication & Message Transport
Section 8.2 of [1] outlines the need for TLS mutual authentication for the SAS and CBSDs/Domain Proxies. This is an opportunity for further development. SASv1.0 simply utilizes a direct socket connection for SAS-CORENET message transport. Section 9.2 of [1] mentions an HTTPS implementation for SAS-CBSD message transportation. An example POST is shown with the URL/resource path syntax included.

#### CPI Information in CBSD Registration
Section 9.3 of [1] mentions the use of digital signatures. The CPI objects are already created, however not yet implemented.

#### Unsuccessful Operation 
Section 8.3.2 of [1] mentions the suggested behavior of a CBSD when it receives a "REG_PENDING" response from the SAS after a Registration Response. A persistence in sending Registration Requests has not been implemented and may prove useful.

#### Unsuccessful Grant Request
In the event that a Grant response does not indicate a fulfilled grant request, the SAS my provide a new set of operation parameters (operationParams). As of SASv1.0, these parameters are printed out and no further action is taken. The WinnForum suggests that the CBSD "decide" if the new operation parameters are sufficient for the node's request, and if so, send a new Grant Request with the new parameters.

### References
[[1] WinnForum Technical Specifications](https://winnf.memberclicks.net/assets/CBRS/WINNF-TS-0016.pdf) 