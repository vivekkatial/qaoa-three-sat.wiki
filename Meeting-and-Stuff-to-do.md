
Optimisation 
-----------
- Nelder-Mead (10 random-restarts*iterations = computational cost)
- Enumerate entire landscape
- CMA-ES (MUST be same number of function evaluations)
- BFGS


Infrastructure
----------------
- Provision experimentation workload
- Build singularity container
- Integrate Mflow Into experiments


Analysis
-------------
- Compare across different trial states
    - Local min *10 different random starts*
    - Add correct solution into `json`
    - Find p(success) on QAOA
    - Find best p(success) on a particular QAOA circuit
    - Find ratio of algo_min/global_min 
    - Fraction of space that ends up in global min FOR that circuit
    - Take Best across
    - Build a LandScape Class


Literature
----------
- Look @ the other papers:
    - MAXCUT QAOA Paper
    - @Charles to send
    - https://arxiv.org/abs/1704.05018 

Instance -> Classical Opt -> QAOA

- Want to pick correct trial states (based on an instance)
- How many random restarts should I do?
- Assume grad desc
- WATCH https://www.youtube.com/watch?v=g3ufzAfTUvQ&ab_channel=SimonsInstitute
- Investigate the work of Catherine McGeoch  (possible examiner - **read these papers:**)
    - https://www.cs.amherst.edu/~ccmcgeoch/cf14-mcgeoch.pdf
    - https://arxiv.org/pdf/1701.04579.pdf 
    - https://arxiv.org/pdf/1508.05087.pdf 


Check on Real Quantum Computer
---------------------------------
- Look at different algorithms as n_rounds
- Different problem instances require more or less rounds??


Matilda
- energy
- p_success
- large n iterations in a plateau that didn't go anywhere
- ROI for Plateau -- how?
- label intsance based on NM performance

- prefer many restarts vs prefer long time to converge
- high tolerance vs lower tolerance
- instance charastertics for heaps of restarts 
- allow upto N restarts 
    - max iter = budget/10
    - prioritise convergence and just count restarts

0. Quantum Approximate Optimization Algorithm: Performance, Mechanism, and Implementation on Near-Term Devices https://arxiv.org/pdf/1812.01041.pdf
1. Barren plateaus in quantum neural network training landscapes (QML)
2. Noise-Induced Barren Plateaus in Variational Quantum Algorithms (Noise real-QC)

- Normalise with respect to instance (energy - scale with respect to global)
- Conduct a grid search to find the global optimum for the grid
- Extra effort to find the optimal value of $\alpha$ and $\beta$
- Then we should see whether true minimum is far 
     - Does working on the optimisation actually pay off?

