From the results of previous optimizations, Ipopt performance better than Snopt with not good initial guesses.

In Ipopt, MA86 is the best linear solver compare to MA57 and MUMPS.

However, with the strange double bouncing, all the solvers cannot solve more than 140 seconds optimizations, which the non-zero elements in Jacobin is only 98, 000.

We were hoping to solve large scaling optimization with over 1 million non-zero elements in Jacobin. 

Maybe changing the definitions of optimization could help avoid the strange bouncing, and eventually let us reach over 1 million large scaling optimizations. 

Therefore, possible future works could be adjusting optimization definition and run large scaling optimizations.
