Ipopt and Snopt are used in this project to solve this large scaling problems, which could have millions of non-zero elements in Jacobian. 

In Ipopt, there are several linear solvers that can be used. For instance, MA series in HSL packages, MUMPS, Pardiso. 
In Snopt, different interfaces can be selected to solve the problem. SnoptA is suitable for beginners, since it does not require user to define nonlinear constraints first. SnoptB is more complex than SnoptA, since it require user to define nonlinear constraints before all linear constraints. The advantage of SnoptB is that it is faster than SnoptA, since it will trying to satisfy nonlinear constraints first.

In this project, MA57, MA86, MUMPS, and SNoptA were chosen as solvers.

![Solvers](https://github.com/HuaweiWang/Dropping-Ball-Optimization/blob/master/pics/OptimizationSolvers.PNG)