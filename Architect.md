The goal of this phase is to start thinking about the architecture of the applications (in each phase) that are going to migrate to the cloud. Do this step twice, once for the Alpha phase, and once for the Beta phase. 


#### Determine list of services

**Goal** 

For each application, determine the list of services it will need access to in the cloud environment. 

**Process**

Here we're determining the ecosystem that needs to support the application when it's in the cloud environment.

* Sit down with the developers and infrastructure team to workshop through the answers for each application. 

**Questions**

* Does the team need a jump box? 
* Does the team need a continuous integration server? 
* Are there any firewalls that need to be put into the place? Or crossed? 
* Might the application need access to an single sign on service (like active directory)?


**Deliverables**

For each application, enumerate the list of tools and services in the ecosystem of the application. These tools and services help determine a healthy environment for the application. 

#### Architect the application for the cloud

**Goal**

Figure out the architecture of the application in the cloud. 

**Questions** 

* Does everything need to be routed through the Trusted Internet Connection (TIC)?
* Does everything need to be routed through a VPN?
* Does the application have the need for  in/outbound traffic?

**Process**

* Determine the network/data topology
* Determine the security boundaries
* After doing this for multiple applications in the phase, document the parts of the configuration that are common. 

**Deliverables** 

A complete diagram of the application as it exists in the cloud provider. Most often, this will be Amazon Web Services. The diagram must also have explanations of all decisions. 


