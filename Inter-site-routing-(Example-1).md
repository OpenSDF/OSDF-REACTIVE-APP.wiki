##
In this example we will show you how can you use OSDF to route different types of traffic between multiple regions which belong to different subnets. Suppose the network topology that we illustrate here: 
![Figure 1](https://github.com/OpenSDF/OSDF-REACTIVE-APP/blob/master/images/example3.png)

1. Suppose we want to configure the network based on the following high level network polices: 

   - *route ping traffic in siteA using the default priority*

   - *route ping traffic in siteB using the default priority*

   - *route ping traffic in siteC using the default priority*
   
   - *route web traffic between sites A and B using the default priority*

   - *route video streaming traffic between sites B and C using the default priority*. 