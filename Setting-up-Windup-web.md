_Notes about how to develop and test._

1) Start WildFly 10 / EAP 7
2) Create an exploded deployment, point it to the exploded WAR in `target/` 

standalone.xml:

```xml
    <deployments>
        <deployment name="windup-web-services" runtime-name="windup-web-services.war">
            <fs-exploded path="/home/ondra/work/Migration/windup-web/services/target/windup-web-services"/>
        </deployment>
    </deployments>
```

Testing
=======

```
cd windup-web/
mvn clean install -DskipTests
cd target
python -m SimpleHTTPServer 8000
http://localhost:8000/windup-web/tests/unit-tests.html
```