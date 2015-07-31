In the basic performance management is to understand the graph.
If you do not understand the meaning of the graph even though no matter how much data to collect you can not solve the problem.

Below is a screen capture of the state monitored by the SCOUTER when increasing the performance test virtual users.
![Screen](https://github.com/scouter-project/scouter/blob/dev/misc/screen/loadtest.png)

Basically, the user calls the service. The service using the resources. 
So, the relationship between them is important.

When a virtual user to infinitely increase then service throughput is increased to saturation point.
And also the response time of the service is that it is infinitely increased, and CPU usage become 100%.

This is no wonder, but in fact that is often ignored these principles.
For example, testing is incorrect, the response time does not increase even though the number of users increase.