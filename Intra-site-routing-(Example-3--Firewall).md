##
In this example, we will show you that how can you use OSDF to enforce an access control policy. Suppose the network topology that we illustrate here: 

![Figure 1](https://github.com/OpenSDF/OSDF-REACTIVE-APP/blob/master/images/example4_siteA.png)

1. Suppose we want to configure the network to enforce the following access control policy between the hosts: 

|               |    H1 (10.0.0.1)   |   (H2) 10.0.0.2   |  (H3) 10.0.0.3 | H4(10.0.0.4)  |
| ------------- | ------------- |--------------|-----------|-----------|
| H1(10.0.0.1)      | NONE          | PING         |  DENY     |    DENY   |
| H2(10.0.0.2)      | PING          | NONE         |  DENY     |    DENY   |
| H3(10.0.0.3)      | DENY          | DENY         |  NONE     |    WEB    |
| H4(10.0.0.4)     | DENY          | DENY         |   WEB     |    NONE   |

2. To enforce the above access control policy, we should define the following high level polices: 
   - Route PING traffic in siteA between H1 and H2 using the default priority. 
   - Route WEB traffic in siteA between H3 and H4 using the default priority. 

3- 