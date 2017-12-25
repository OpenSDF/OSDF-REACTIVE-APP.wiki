##
In this example we will show you how can you use OSDF to route different types of traffic between multiple regions which belong to different subnets. Suppose the network topology that we illustrate here: 
![Figure 1](https://github.com/OpenSDF/OSDF-REACTIVE-APP/blob/master/images/example3.png)


Suppose we want to configure the network based on the following high level network polices: 

   - *Route ping traffic in siteA using the default priority*

   - *Route ping traffic in siteB using the default priority*

   - *Route ping traffic in siteC using the default priority*
   
   - *Route web traffic between sites A and B using the default priority*

   - *Route video streaming traffic between sites B and C using the default priority*. 

To achieve the above goal, we should do the following steps: 

1. First change the current directory to  the *example1* directory using the following command:
    
  - *cd  OSDF-REACTIVE-APP/osdf-reactive/src/main/java/org/osdfreactive/tools/mininet/example3*

2. Execute the following scripts from two separate terminals to setup a mininet simulation scenario, define required regions, post configuration details, and enter the polices into the system. 
   - *sudo python example3.py*
   - *regions.sh*
   - *sudo python config.py*
   - *sudo python polices.sh*

3. After the above steps, we need to run ping between the end hosts in each region to let the controller detects them (i.e. The controller needs to know about MAC address of the end hosts to do destination MAC address rewriting for inter domain routing operation) . Then, we should be able to route web and video streaming traffic between the regions based on the above polices. 
  
4- To test the inter-domain routing operation, we can run TCP connections using iperf on ports 80 and 8080 for web and video traffic respectively. 



