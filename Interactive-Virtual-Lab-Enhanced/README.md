# Interactive Virtual Laboratory – Enhanced Edition

A browser-based CSE learning project built using HTML, CSS and vanilla JavaScript. It runs on Windows 11 / HP Victus using VS Code and Live Server. No Node.js or database installation is required.

## Experiments included
1. Digital Logic Gates – input switches, gate selection and live truth table.
2. Number Systems – binary, octal, decimal and hexadecimal conversion with validation.
3. Network Packet Simulator – visual packet path and illustrative hop/delay information.
4. CPU Scheduling – FCFS, non-preemptive SJF and Round Robin; Gantt chart, average waiting and turnaround time. All arrivals are assumed to be zero.
5. DBMS Query Lab – sample SELECT, WHERE, ORDER BY and INSERT commands. It is a limited teaching simulator, not a full SQL engine; data resets on refresh.
6. Sorting Visualiser – Bubble, Selection and Insertion sort with operation counts and charts.
7. Stack & Queue – push/pop and enqueue/dequeue with overflow limits.
8. Page Replacement – FIFO and LRU with frame count, hits, faults and fault-rate chart.
9. Searching – Linear and Binary Search with comparison counts. Binary Search sorts a copy first.
10. Caesar Cipher – configurable encryption and decryption. Educational only, not secure cryptography.

## Run on HP Victus (Windows 11)
1. Download and extract the ZIP.
2. Open the extracted `Interactive-Virtual-Lab-Enhanced` folder in VS Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and select **Open with Live Server**.
5. Use the experiment cards, enter your own inputs and run the simulations.

You can also open `index.html` directly in a browser, but Live Server is recommended.

## GitHub and Vercel
- Create a new GitHub repository for this project only.
- Upload the contents of this folder (not the ZIP file).
- Import that repository into Vercel.
- Framework preset: Other; Build command: leave empty; Output directory: `.`.
- Deploy. The project is static and does not require environment variables.

## Presentation suggestions
For each experiment, explain: Aim → Theory → Input → Procedure → Output → Observation → Conclusion. Use the Print / Save as PDF option inside an experiment to save a simple record of the current experiment view.

## Limitations
All modules are client-side educational simulations. No real packets are transmitted; SQL is a small supported subset; the Caesar cipher is not secure; CPU scheduling assumes all processes arrive at time zero. Charts are drawn in the browser with Canvas.
