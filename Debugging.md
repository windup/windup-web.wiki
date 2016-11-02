## Debugging unit tests with maven

### Debugging tests code
Run maven with command `mvnDebug` or use `-Dmaven.surefire.debug` java property more at http://maven.apache.org/surefire/maven-surefire-plugin/examples/debugging.html

### Debugging server calls during tests
Run maven with parameter:
`-Dserver.jvm.args="-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=y"`

## Debugging application
Run wildfly with `--debug` parameter

## Inspecting the H2 database
http://www.jboss.org/quickstarts/eap/h2-console/