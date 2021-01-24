# Debugging the Mass Effect Trilogy

P L A C E H O L D E R

Topics include:
 - Available debugging tools for each game
 - ProcMon tutorial debugging
 - ME3Logger + ME3Explorer debugging
 - Mod Manager debugging


## Using Process Monitor (ProcMon)
Process Monitor is a very useful utility that logs tons of things a process does, from file reading, registry key reading, subprocess start/stop, thread start/stop... While a lot of these features are not useful to us, ones such as ReadFile are. We're going to go through a scenario and use ProcMon to try and identify the issue.

![ProcMon UI](https://i.imgur.com/lENtd7g.png)

### Download ProcMon
You'll need to download ProcMon to get started, which you can download [from Microsoft](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon). Extract it, run it, and accept the EULA.