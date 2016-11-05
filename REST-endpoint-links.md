# REST endpoint links

### Windup, misc
* Resteasy registry - endpoints: <http://localhost:8080/windup-web-services/rest/resteasy/registry>
* Resteasy furnace - endpoints:  <http://localhost:8080/windup-web-services/rest-furnace/resteasy/registry>
* Windup config: <http://localhost:8080/windup-web-services/rest/configuration>

### Apps
* <http://localhost:8080/windup-web-services/rest/registeredApplications/list>  
0/applicationGroup/executions/0/id


### Graph
* GET <http://localhost:8080/windup-web-services/rest-furnace/graph/{executionID}/{id}>  
  Ex: <http://localhost:8080/windup-web-services/rest-furnace/graph/1871/3584>
* GET <http://localhost:8080/windup-web-services/rest-furnace/graph/{executionID}/by-type/{vertexType}>  
  Ex: <http://localhost:8080/windup-web-services/rest-furnace/graph/1871/by-type/WarArchiveModel>
* GET <http://localhost:8080/windup-web-services/rest-furnace/graph/by-type/{type}>  
  Ex: <http://localhost:8080/windup-web-services/rest-furnace/graph/by-type/WarArchiveModel>
* POST - create, PUT - update, DELETE - delete
* Test - returns static string: <http://localhost:8080/windup-web-services/rest-furnace/graph/test>


### File 
* <http://localhost:8080/windup-web-services/rest/file/pathExists>
{path=x}

Base: <http://localhost:8080/windup-web-services/rest/>  
RestEasy docs: http://docs.jboss.org/resteasy/docs/3.0.19.Final/userguide/html_single/index.html