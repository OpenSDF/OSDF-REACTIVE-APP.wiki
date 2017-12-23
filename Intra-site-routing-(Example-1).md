## 
In this example, we will show you how can you use osdf-reactive application to configure a leaf-spine network topology to route different types of traffic between a set of end hosts which belong to the same subnet as follows:

1. First change directory to *example1* directory using the following command:
   - **cd  OSDF-REACTIVE-APP/osdf-reactive/src/main/java/org/osdfreactive/tools/mininet/example1**

2- Execute the following scripts from two separate terminals to setup a mininet leaf-spine network topology, define a region that we call it siteA in this example, and post configuration details using REST API:
   - **sudo python leaf_spine.py**
   - **leafspineregions.sh**
   - **sudo python config.py** 