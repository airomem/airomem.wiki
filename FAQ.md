
# Typical questions and answers
## SO all the data must fit into RAM? Seems huge limitation.
Yes it is indeed so. The point is how  many systems are really affected by this limit.
As for July 2014 one can buy 8GB of RAM for ~ 200$. It is less that one day sallary of a developer...
What can be stored in 8GB of RAM:
 - over 40 milions of user accounts with basic user data (name, lastname, email...),
 - info about monthly income for 100 Years for 1000000 people
 
If estimations show that data volume is going to exceed 32 GB it may be sensible to consider other options.
## The data is only in RAM. Will it be simply lost after restart, failure?
Absolutely not. Data will be preserved. This is achieved by replying all _transactions_ on last _snapshot_ of system. 

