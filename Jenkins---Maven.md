### **Setting up Jenkins:**
* download Jenkins from https://www.jenkins.io/
* Java must be previously installed (version 8 or 11)
* then execute:
`java -jar jenkins.war`
* while it is installing, key will show up that you need to copy to unlock Jenkins
* go to browser and type localhost:8080 (default port is 8080 but you can change it)

### **Clone a repository:**
* clone a repository on your machine
`git clone https://github.com/g0t4/jgsu-spring-petclinic.git`

* go to cloned directory
* execute Maven commands, one by one
`./mvnw compile`
`./mvnw test`
`./mvnw package`

* then execute:
`java -Dserver.port=8081 -jar target/spring-petclinic-2.3.1.BUILD-SNAPSHOT.jar`
_-Dserver.port=8081 is added because you already userd port 8080 and you need to change it to some other port_

### **Jenkins**:
* if builds are successful you can then try doing that with Jenkins (when you build a job you need to be careful if the name of main branch is main or master!!!):

* create a freestyle project
* in the Build part - execute shell:
`./mvnw compile`
* then you can also add
`./mvnw package`

* in post build part add Archive the artifacts:
`target/*.jar`

* if  you want to see a report, in the post build par add Publish JUnit test result report:
`target/surefire-reports/*.xml`

* build job