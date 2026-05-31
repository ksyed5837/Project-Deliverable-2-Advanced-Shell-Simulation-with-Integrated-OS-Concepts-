Project Deliverable 2 - Process Scheduling
Advanced Shell Simulation with Integrated OS Concepts

OVERVIEW
This project extends the Deliverable 1 Python shell by adding internal process scheduling simulation.
The shell now supports Round-Robin Scheduling and Priority-Based Scheduling.

FILES INCLUDED
- myshell_d2.py: Main Python shell source code for Deliverable 2
- README.txt: Instructions to run and test the program
- sample_commands.txt: Example commands used for testing
- sample_run_output.txt: Sample output from the scheduler demonstration
- Deliverable2_Report.docx: Ready-to-submit report
- screenshots/: Screenshots showing Round-Robin, Priority Scheduling, and performance metrics

REQUIREMENTS
- Python 3.x
- Windows Command Prompt, PowerShell, macOS Terminal, or Linux Terminal

HOW TO RUN
1. Open Command Prompt or Terminal.
2. Navigate to the folder containing myshell_d2.py.
3. Run:

   python myshell_d2.py

   If that does not work, try:

   python3 myshell_d2.py

SCHEDULING COMMANDS
- addproc <name> <burst_time> <priority> [arrival_time]
  Adds a simulated process.

- listproc
  Lists all simulated processes.

- clearproc
  Clears all simulated processes.

- rr <time_quantum>
  Runs Round-Robin Scheduling using the specified time quantum.

- priority
  Runs Priority-Based Scheduling. Lower priority number means higher priority.

- sched_demo
  Loads sample processes for testing.

EXAMPLE TEST RUN
Run the shell and enter:

sched_demo
rr 2
priority
exit

WHAT THE OUTPUT SHOWS
Round-Robin Scheduling:
- Shows configurable time quantum
- Shows each process running for one time slice
- Shows process switching
- Shows final waiting time, turnaround time, and response time

Priority Scheduling:
- Shows highest-priority process running first
- Shows FCFS behavior when priorities are equal
- Shows preemption when a higher-priority process arrives
- Shows final waiting time, turnaround time, and response time

DELIVERABLE 1 COMMANDS STILL SUPPORTED
The shell still supports built-in commands from Deliverable 1, including:
cd, pwd, exit, echo, clear, ls, cat, mkdir, rmdir, rm, touch, kill, jobs, fg, bg
