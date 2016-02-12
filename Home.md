Welcome to the emNutt wiki!
## Communication:
* https://ihris.slack.com/archives/idhack2016
* https://ihris.slack.com/archives/macm

## Resources:
* mACM standard: http://ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_Suppl_mACM.pdf
* FHIR Reources:
* * http://hl7.org/fhir/2015May/communication.html
* * http://hl7.org/fhir/2015May/patient.html
* * http://hl7.org/fhir/2015May/practitioner.html
* * https://www.hl7.org/fhir/datatypes.html#Identifier   Identifier data type

## Example Code:
Example JQuery code to initiate a Report Alert 
  https://github.com/openhie/openinfoman-dhis/blob/master/dhis-apps/macm-reporter/index.html 
In particular take a look at:
* mACMReporter.prototype.CreatePayload 
* mACMReporter.prototype.SendMessage 

Identifiers are linked to for patients and providers in these above FHIR resources.  This could be phone or email (according to the spec).  They could also be user ids for software applications.  For example a user id in DHIS2 is linked with:
* provider.identifier.system = http://play.dhis2.org/demo 
* provider.identifier.value = the user ID


## FHIR Server

