<h1>Secure Programming Vulnerability Analysis</h1>

<h2>Binary Exploitation, Secure Coding & Vulnerability Mitigation Labs</h2>

<p>
  This repository contains a collection of secure programming laboratory projects
  completed as part of the <strong>M1 CSSE / M1 CYBERUS Secure Programming</strong>
  course. The projects were completed by <strong>Assan</strong> and
  <strong>Rena</strong> and focus on vulnerability analysis, reverse engineering,
  binary exploitation, secure coding practices, and mitigation techniques in C programs.
</p>

<hr>

<h2>📘 Overview</h2>

<p>
  These labs explore how insecure C applications can be analyzed, exploited,
  patched, and hardened against real-world attacks. The projects involve both
  static and dynamic analysis techniques using tools such as Ghidra, GDB,
  Valgrind, and Linux debugging utilities.
</p>

<p>
  Across the reports, we investigated stack-based buffer overflows, heap
  overflows, race conditions, unsafe input handling, TOCTOU vulnerabilities,
  insecure compiler configurations, LD_PRELOAD exploitation, and privilege
  escalation risks in vulnerable Linux binaries.
</p>

<hr>

<h2>🔬 Projects Included</h2>

<h3>Project Lab Report 1 – Door Locker Binary Analysis</h3>

<ul>
  <li>Reverse engineering using Ghidra</li>
  <li>Buffer overflow analysis</li>
  <li>LD_PRELOAD exploitation</li>
  <li>Threat modelling</li>
  <li>Memory corruption vulnerabilities</li>
  <li>Secure compilation mitigations</li>
</ul>

<h3>Project Lab Report 2 – Secure Programming Analysis</h3>

<ul>
  <li>Static code review</li>
  <li>Unsafe input handling analysis</li>
  <li>Legacy compiler flag analysis</li>
  <li>Stack canary protections</li>
  <li>Executable stack vulnerabilities</li>
  <li>Code patching and mitigation</li>
</ul>

<h3>Project Lab Report 3 – Secure File Utilities</h3>

<ul>
  <li>Heap overflow analysis</li>
  <li>TOCTOU race condition exploitation</li>
  <li>Symlink attacks</li>
  <li>Valgrind dynamic analysis</li>
  <li>Privilege escalation risks</li>
  <li>Secure file handling design</li>
</ul>

<hr>

<h2>🛠 Tools & Technologies</h2>

<ul>
  <li>Ghidra</li>
  <li>GDB</li>
  <li>Valgrind</li>
  <li>Linux ELF Binaries</li>
  <li>C Programming</li>
  <li>gcc / Makefiles</li>
  <li>LD_PRELOAD</li>
  <li>Static Analysis</li>
  <li>Dynamic Analysis</li>
  <li>Secure Compilation Flags</li>
</ul>

<hr>

<h2>⚠ Vulnerabilities Studied</h2>

<ul>
  <li>Stack-based buffer overflows</li>
  <li>Heap buffer overflows</li>
  <li>TOCTOU race conditions</li>
  <li>Unsafe use of scanf() and gets()</li>
  <li>Executable stack vulnerabilities</li>
  <li>RELRO bypass risks</li>
  <li>ASLR bypass considerations</li>
  <li>Unchecked return values</li>
  <li>Improper input validation</li>
  <li>Privilege escalation vectors</li>
  <li>Symlink attacks</li>
</ul>

<hr>

<h2>🛡 Security Mitigations Explored</h2>

<ul>
  <li>Stack canaries</li>
  <li>RELRO</li>
  <li>PIE / ASLR</li>
  <li>FORTIFY_SOURCE</li>
  <li>Non-executable stacks</li>
  <li>Safer input handling using fgets()</li>
  <li>Race-resistant file handling</li>
  <li>Defensive error handling</li>
  <li>Secure compiler hardening flags</li>
</ul>

<hr>

<h2>📂 Repository Structure</h2>

<pre>
Secure-Programming-Vulnerability-Analysis/
│
├── README.md
│
├── report1/
│   ├── Project_labReport1_Rena_Assan.pdf
│   └── exploits/
│
├── report2/
│   ├── Group_1_F_report.pdf
│   ├── Group_1_F_patch.txt
│   └── patches/
│
├── report3/
│   └── Group_1_F_Report.pdf
│
├── images/
│   ├── ghidra-analysis.png
│   ├── valgrind-results.png
│   ├── exploit-demo.png
│   └── overflow-analysis.png
│
└── docs/
    ├── mitigation-notes.md
    ├── exploitation-techniques.md
    └── secure-coding-notes.md
</pre>

<hr>

<h2>🚀 Key Learning Outcomes</h2>

<ul>
  <li>Understanding real-world memory corruption vulnerabilities</li>
  <li>Learning reverse engineering techniques</li>
  <li>Exploring binary exploitation workflows</li>
  <li>Applying secure coding practices in C</li>
  <li>Understanding Linux binary protections</li>
  <li>Analyzing race conditions and privilege escalation paths</li>
  <li>Using dynamic analysis tools for vulnerability discovery</li>
</ul>

<hr>

<h2>📄 Course Information</h2>

<table>
  <tr>
    <td><strong>Course</strong></td>
    <td>M1 CSSE / M1 CYBERUS – Secure Programming</td>
  </tr>
  <tr>
    <td><strong>Project Type</strong></td>
    <td>Security Laboratory Reports</td>
  </tr>
  <tr>
    <td><strong>Focus</strong></td>
    <td>Binary Security, Exploitation & Mitigation</td>
  </tr>
</table>

<hr>

<h2>👥 Contributors</h2>

<ul>
  <li>Assan</li>
  <li>Rena</li>
</ul>

<hr>

<h2>🎯 Conclusion</h2>

<p>
  These projects provided practical experience in identifying, exploiting,
  patching, and mitigating vulnerabilities in insecure Linux binaries. The labs
  strengthened understanding of secure systems programming, defensive coding,
  memory safety, and modern binary hardening techniques used in cybersecurity
  and software security engineering.
</p>

<hr>

<h2>🏷 Tags</h2>

<p>
  <code>secure-programming</code>
  <code>binary-exploitation</code>
  <code>ghidra</code>
  <code>valgrind</code>
  <code>buffer-overflow</code>
  <code>memory-corruption</code>
  <code>linux-security</code>
  <code>reverse-engineering</code>
  <code>cybersecurity</code>
  <code>secure-coding</code>
</p>
