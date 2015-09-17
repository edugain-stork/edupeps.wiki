# ---WORK IN PROGRESS---
# About eduGAIN and STORK
Person mobility is a fact nowadays. People move either temporally or indefinitely to new locations to carry on their businesses. The EU has, since its conception, supported the mobility freedom across the integrating countries, persons move between countries as has never be seen before. In a more restricted way, researchers, students, teachers and in general education related personnel collaborate, visit and in conclusion
move between research and education entities broadly.

STORK and its natural continuation STORK 2.0, are EU co-funded projects under the ICT Policy Support Programme of the Competitiveness and Innovation Framework Programme (CIP). Secure idenTity acrOss boRders linKed (STORK) 2.0 aims to contribute to the realization of a single European electronic identification and authentication area. STORK 2.0 consortium is composed of 19 different member states and provides a distributed pilot infrastructure to enable cross-border interoperability of existing national electronic identity schemes. The idea is to allow anyone to be able to start a company, get tax
refund, or obtain university papers without physical presence; all that is needed to access this services is to enter personal data using a national eID, and the STORK platform will obtain the required guarantee (authentication) from government.

STORK makes use of the user-centric approach in order to guarantee the user privacy. The role of the STORK platform is to identify a user who is in a session with a service provider, and to send his data to the service. Whilst the service provider may request various data items, the user always controls the
data to be sent.

EduGAIN is a service developed within the GÉANT project. eduGAIN interconnects identity federations around the
world, simplifying access to content, services and resources for the global research and education community. eduGAIN enables the trustworthy exchange of information related to identity, authentication and authorisation (AAI) by coordinating elements of the federations technical infrastructure and providing a policy framework that controls this information exchange. In the eduGAIN model there is usually one Identity Federation per country participating and by 2014 eduGAIN counts 24 Identity Federations as members, while 7 more are
in the process of joining. These numbers account for 100% coverage of the production Identity Federations for Research and Education globally. Typically in eduGAIN, the federations rely on the home organizations of the users (in practice IT department of universities and research institutes) to operate Identity Providers.

# The eduPEPS
This piece os software is the implementation of the solution proposed to integrate eduGAIN and STORK. The name eduPEPS comes from the union of eduGAIN and PEPS (Pan European Proxy Service), the backbone STORK element.

The role of this software is acting as a proxy where the translation between SAMLint <--> SAMLstork and the attribute mapping is done. This software is a proof of concept and is provided as it is.

This work is being done as part of the Géant GN4 project in collaboration with eid Stork2.

# Installation
## Pre-requisites
Here are listed the versions of the software used during our pilot. The software can probably work with older and newer versions. The software has been tested over debian but there is no restriction in running it in any other platform.
- Tomcat7 (7.0.28 recommended)
- Maven2 (2.2.1)
- oracle java2 sdk (1.7.0 Do not forget to make sure oracle java is being used. In debian: update-java-alternatives -s j2sdk1.7-oracle)
- git (any version would do)


## Cloning and building
In any of your home directories, exec the following commands
- git clone https://github.com/edugain-stork/edupeps.git
- cd edupeps

Install STORK2 binary packages
- mvn install:install-file -DgroupId=eu.stork -DartifactId=SamlEngine -Dversion=1.4.2 -Dpackaging=jar -Dfile=WebContent/WEB-INF/lib/SamlEngine-1.4.2.jar
- mvn install:install-file -DgroupId=eu.stork -DartifactId=Commons -Dversion=1.4.2 -Dpackaging=jar -Dfile=WebContent/WEB-INF/lib/Commons-1.4.2.jar
- mvn install:install-file -DgroupId=eu.storkWebedu -DartifactId=translator -Dversion=0.0.1-SNAPSHOT -Dpackaging=jar -Dfile=WebContent/WEB-INF/lib/translator-0.0.1-SNAPSHOT.jar

Finally build
- mvn clean package
(A lot of downloads should occur if it is a clean machine or you don't develop a lot with java)
This will create target/edupeps-0.0.2.war




## Deploying
We are going to use $TOMCAT as your tomcat deployment path and $EDUPEPS as the path where you downloaded and build this software.
- cd $TOMCAT/webapps/
- ln -s $EDUPEPS/target/edupeps-0.0.2.war edupeps.war
edupeps path will be created automatically by tomcat, if not restart the service.

## Configuring
### src/main/resources/proxyconfig.properties
In this file values such as service urls are configured. Also static metadata information regarding attributes to request is set.
- proxy.peps <-- url for the Stork PEPS to which the eduPEPS will send the authentication requests when acting as a eduGAIN IdP.
- proxy.sp* <-- variables used in STORK to identify a precise SP.
- proxy.apps <-- With this variable we can create as many applications (e.g: APP1) as needed to which set metadata information:
  * proxy.apps.APP1.mandatoryattributes <-- Attributes to be requested as mandatory to STORK, if any of these attributes is not found authentication is broken.
  * proxy.apps.APP1.optionalattributes <-- Attributes to be requested as optional to STORK, if any of these attributes is not found the situation is just ignored
  * proxy.apps.APP1.url <-- Source service url.

### src/main/resources/SignModule_SP.xml
This file has the STORK signature configuration with which STORK entities are entrusted. The information is stored in JKS format. For more information about practical use of jks visit https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html

### src/main/resources/en.properties
### src/main/resources/es.properties
These files contain the messages in English and Spanish correspondingly.



