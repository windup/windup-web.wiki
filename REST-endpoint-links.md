# REST endpoint links

### Misc

<http://localhost:8080/windup-web-services/rest/configuration>

### Apps
<http://localhost:8080/windup-web-services/rest/registeredApplications/list>  
0/applicationGroup/executions/0/id

### Graph
GET <http://localhost:8080/windup-web-services/rest/graph/{executionID}/{id}>

GET <http://localhost:8080/windup-web-services/rest/graph/{executionID}/by-type/{vertexType}>

POST - create, PUT - update, DELETE - delete


### File 
<http://localhost:8080/windup-web-services/rest/file/pathExists>
{path=x}

Base: <http://localhost:8080/windup-web-services/rest/>