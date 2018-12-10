From the results of previous optimizations, Ipopt performance better than Snopt with not good initial guesses.

In Ipopt, MA86 is the best linear solver compare to MA57 and MUMPS.

However, with the strange double bouncing, all the solvers cannot solve more than 140 seconds optimizations, which the non-zero elements in Jacobin is only 98, 000.

We were hoping to solve large scaling optimization with over 1 million non-zero elements in Jacobin. 

Maybe changing the definitions of optimization could help avoid the strange bouncing, and eventually let us reach over 1 million large scaling optimizations. 

Therefore, possible future works could be adjusting optimization definition and run large scaling optimizations.

**The previous issue of not able to optimize long trajectory is because of the limitations of bounds.**

In this ball bouncing optimization, contact model has a very large stiffness, in which a small change of motion will result a large change of force. In the previous optimization, the bounds of external force is defined between [-100, 100] N. This force bounds limited the motion changes in optimization, which result the strange motion the middle of optimization trajectory.

To solve this problem, larger bounds of external force is needed, for example, [-1e5, 1e5]. This can give a very large bounds of motion. Also, the optimization time reduced ten times more.  
