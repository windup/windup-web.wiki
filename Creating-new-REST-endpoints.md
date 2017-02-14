# Rest end point in Web Support Addon
There is one limitation for return types of Rest End point method:

* It requires to be known to windup-web-services, so use only Java Types like `java.lang.Object`, Collections, ... etc. NOT Windup Types otherwise it could end up with `java.lang.TypeNotPresentException` even a Type is dependency in provided scope.

