##
In this example, we will show you that how can you use OSDF to enforce an access control policy. Suppose the network topology that we illustrate here: 

![Figure 1](https://github.com/OpenSDF/OSDF-REACTIVE-APP/blob/master/images/example4_siteA.png)

Suppose we want to configure the network to enforce the following access control policy between the hosts: 

|               |    10.0.0.1   |   10.0.0.2   |  10.0.0.3 | 10.0.0.4  |
| ------------- | ------------- |--------------|-----------|-----------|
| 10.0.0.1      | None          | PING         |  DENY     |    DENY   |
| 10.0.0.2      | Content Cell  | Content Cell | C         |           |
| 10.0.0.3      | Content Cell  | Content Cell | C         |           |
| 10.0.0.4      | Content Cell  | Content Cell | C         |           |