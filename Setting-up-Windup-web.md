_Notes about how to develop and test._

Testing
=======

```
cd windup-web/
mvn clean install -DskipTests
cd target
python -m SimpleHTTPServer 8000
http://localhost:8000/windup-web/tests/unit-tests.html
```