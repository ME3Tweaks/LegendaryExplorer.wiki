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

### Download & setup ProcMon
You'll need to download ProcMon to get started, which you can download [from Microsoft](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon). Extract it, run it, and accept the EULA.

ProcMon logs everything by default on first run. You will need to make sure you immediately drop filtered events and stop the capture - ProcMon can crash your system if you leave it unattended, as it will use all available memory. Go to Filter > Drop Filtered Events.

![Drop Filtered Events](https://i.imgur.com/g2A1Tcu.png)

The toolbar at the top of ProcMon is where useful actions are performed. The ones we will care about are Capture enable/disable, Autoscroll, Clear log, and Filter.

![Toolbar](https://i.imgur.com/h3CdtOV.png)

Capture enable/disable is the magnifying glass, with the items directly to the right of it being autoscroll, clear log, and filter, in order. At this time you should disable capture and clear the log. You can tell capture is disabled when the log is cleared by looking at the bottom left of the window.