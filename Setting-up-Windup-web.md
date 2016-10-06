_Notes about how to develop and test._

How to [setup windup-web video](https://www.youtube.com/watch?v=Bh-mAFQZk6Q).

1. Build windup core (and all it needs before that).
1. Build `windup-web`.
1. Configure WildFly JMS queues. [CLI script](https://github.com/windup/windup-web/blob/master/scripts/eap-setup.cli):

    > jms-queue add --queue-address=executorQueue --entries=queues/executorQueue
    > jms-queue add --queue-address=statusUpdateQueue --entries=queues/statusUpdateQueue

1. [Install and configure Keycloak](https://github.com/windup/windup-web/blob/master/KEYCLOAK-SETUP.md)
1. Start WildFly 10 / EAP 7
1. Deploy `windup-web/services`.
2. Create an exploded `windup-web/ui` deployment, point it to the exploded WAR in `target/` 

In `standalone.xml`:

```xml
    <deployments>
        <deployment name="windup-web-services" runtime-name="windup-web-services.war">
            <fs-exploded path="/home/ondra/work/Migration/windup-web/services/target/windup-web-services"/>
        </deployment>    
        <deployment name="windup-web" runtime-name="windup-web.war">
            <fs-exploded path="/home/ondra/work/Migration/windup-web/ui/target/windup-web"/>
        </deployment>
    </deployments>
```

Once this is set up, you can undeploy and deploy using CLI:

    undeploy windup-web-services.war
    /deployment=windup-web/:deploy
    
    ## This wouldn't work because it would not add the .war suffix:
    deploy   /home/ondra/work/Migration/windup-web/services/target/windup-web-services --unmanaged


Testing
=======

```
cd windup-web/
mvn clean install -DskipTests
cd target
python -m SimpleHTTPServer 8000
http://localhost:8000/windup-web/tests/unit-tests.html
```