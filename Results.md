Here is 20 seconds optimization with MA57 solver. Optimization was able to find the minimum sum-square value of external force, as well as go through the required targets 

![MA57 Results](https://github.com/HuaweiWang/Dropping-Ball-Optimization/blob/master/pics/MA57Results.PNG)

Video of ball bouncing movement and external force is shown in this [https://youtu.be/nFK5UY6CmcU](video).

Time cost of different solvers in solving different bouncing trajectory length is shown below. Below 100 seconds optimization trajectory, time consuming is gradually increasing in Ipopt linear solver. Above 100 seconds optimization trajectory, time consuming increased rapidly. 

![Primary Result](https://github.com/HuaweiWang/Dropping-Ball-Optimization/blob/master/pics/PrimaryResults.PNG)


Theoretically, optimize this system with hundreds of seconds trajectory should not cost 10 hours of time. One reason that cost a lot of time is because the strange bouncing at 17th second at MA57 results. It has two bottom peaks at a very short time period, which make the constraints hard to satisfied.

In Snopt, this effect happened even more. Almost every contact is not in smooth. 

![Snopt Result](https://github.com/HuaweiWang/Dropping-Ball-Optimization/blob/master/pics/SnoptResults.PNG)