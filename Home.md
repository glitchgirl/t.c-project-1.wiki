🌈 
What has been done so far:  
Reads information from a file IFF   
file exists   
file path is complete   
file ends in DFA (capt doesn't matter)
Saves each line in the file in its own string  
Created distinct table, which checks if states are the same and if at least one is, change it's value to 1


***
What still needs to be done:    
<b>ERROR CHECKING</b> 
-See project board  
DFA Class?  
Print out new states
step 2
Step 2. Loop until there is no change in the table contents:
For each pair of states (p, q) ∈ Q × Q:
For each alphabet symbol a ∈ Σ:
If distinct(p, q) = 0 and distinct(δ(p, a), δ(q, a)) = 1, then set distinct(p, q) = 1.
The point of step two is to look at the trans function and see if any non final state trans go to the same state on the same alphabet thing. So like if your only final state is 2 and you have the states 0,1,2,3 you want to look at all the pairs that move on the same alphabet symbol to the same state. For example, if state 0 moves to state 3 on a 1, and state 1 moves to state 3 on a 1, because neither of these are final, they are equivalent because they accept the same language
while(distinct[everywhere]!=distinct[everywhere])-- what would be a better condition? maybe a number that will change?
{
foreach(pair x in pairOfStates)
{
foreach(string letter in alpha)
{
using trans
go to position x,x in pos, then x in alpha then compare these to position x,x in trans, then if you have that pair (i.e 2,a x) look at the third number in trans, and compare it to x+1, x pos x in alpha. I
}
}
}
***
Problems:
<b>NO UGLY ERRORS<b/>
***

            string[] states = {"0","1","2","3","4","5"};
            string[] alpha = { "1", "2" };
            string[,] transfunc = new string[7,3] { { "0", "1", "3" }, { "0", "2", "4" }, { "1", "2", "3" }, { "2", "1", "5" }, { "3", "1", "2" }, { "4", "2", "1" }, { "5", "1", "4" } };
            string[] start = {"0"};
            string[] final = {"1"};