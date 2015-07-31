In the beginning the performance management is to understand performance graphs.
If you do not understand the meaning of the graph even though no matter how much data to collect you can not solve the problem.

Below is a screen capture of the state monitored by the SCOUTER when increasing the performance test virtual users.
![Screen](https://github.com/scouter-project/scouter/blob/dev/misc/screen/loadtest.png)

Basically, users calls the services. The services are using the resources. 
So, the relationship between them is important.

When the number of virtual users to infinitely increase then service throughput is increased to saturation point. And also the response time of the service is increased, and CPU usage become 100%.

This is no wonder, but in fact that is often ignored these principles.
For example, testing is incorrect, the response time does not increase even though the number of users increase.

