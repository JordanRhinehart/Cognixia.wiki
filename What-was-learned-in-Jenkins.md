Jenkins is used to facilitate CI/CD.

CI helps to ensure that committed code does not break any code that has already been written. Frequent pushing on the CI helps to catch bugs early. 

Jenkins is a build server.

Developer builds code -> code goes to the github repository -> code goes to Jenkins where it is automatically/manually tested for quality assurance -> Code is either sent back to the developer or is sent to the production line depending on the quality of the code. 


Continuous Delivery is the constant delivery of code to the QA team/ or the customer that hired the production team for review and inspection. 

Continuous deployment is the ability to deploy code to production/or to the customer base to be bought/updating their current service, as soon as it is ready. 


To use Jenkins, if you are on localhost, you must use the localhost port that uses Jenkins. If you are on a remote server, you must use your IP address.

A jenkins job is nothing more than a task. 

*= minute 
 * = hour 
 * = day of month
 *  month of the year
*  day of the week

Is crontab format

*/5 * * * * would be for every five minutes. 

crontab.guru is a website that helps you to use crontab alot easier. 

github hook trigger will build to jenkins whenever there is a new commit. 


Upstream in Jenkins describes where a job build trigger is coming from, whereas downsteam is the job that will trigger if this job is completed. 

There may be some cases where it would be best to execute the downstream job even if the upstream job fails. 


LDAP is the database with the details of all of the users. 


