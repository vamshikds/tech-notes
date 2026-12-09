# IGNOU BCS-111: Top 50 High-Frequency Exam Questions & Memory Guide
**Target Exam:** Term-End Examination (December 12, 2026)  
**Source Coverage:** 7 Past TEE Papers (June 2023 – June 2026) & Official IGNOU Blocks 1, 2, and 3  

---

## 🧠 Quick Memory & Recollection Tips (For Fast Exam Recall)
Since you mentioned struggling to retain what you read, use these four exam-hall techniques over the next 72 hours:

1. **The "3-Word Anchor" Rule:** Do not try to memorize full paragraphs. Memorize **only the 3–5 word mnemonic** for each question. In the exam hall, write those 3–5 keywords in the margin first, then expand each keyword into two clean sentences.
2. **Cover-and-Write (Active Recall):** Read a question and its mnemonic, look away from the screen, and scribble the sub-headings on rough paper. Passive re-reading creates familiarity, not memory; writing forces retrieval.
3. **Draw First, Write Second:** For any question involving hardware, networks, OS, or architecture, sketch a quick **labeled block diagram** first. Looking at your own diagram automatically reminds you of the points to explain below it.
4. **The 10-Minute Morning Dump:** Each morning before studying new topics, spend 10 minutes writing down as many mnemonics from the previous day as you can remember without looking.

---

## 🔥 Tier 1: Must-Do Questions (Appeared in 4 to 6 of 7 Papers)

### 1. Explain the 5 Core Services of an Operating System
* **Frequency:** 6 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 2, Unit 2 (Sec 2.3.1–2.3.5)  
* **Past Appearances:** Jun 23 Q1(g), Dec 23 Q1(d), Jun 24 Q3(a), Dec 24 Q1(d), Jun 25 Q2(b), Dec 25 Q2(c)  
* **Mnemonic:** **`C`an `P`aul `M`anage `F`iles `I`nside?** *(Command, Process, Memory, File, I/O)*  
* **Exam Answer:**
  1. **Command Processor / User Interface:** Accepts user commands via CLI or GUI and passes them to the OS kernel.
  2. **Process Management:** Creates, schedules, suspends, and terminates programs; allocates CPU time slices across multitasking processes.
  3. **Memory Management:** Tracks free/occupied RAM blocks, allocates memory to active programs, and deallocates it upon exit.
  4. **File Management:** Organizes data into directories/files, handles creation, deletion, and enforces read/write permissions.
  5. **I/O Device Management:** Uses device drivers and buffers to coordinate data transfer between the CPU and peripherals (printers, disks).

---

### 2. Explain IPv4 Addressing Structure (32-Bit, Octets, Network/Host ID & Subnet Mask)
* **Frequency:** 6 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.8.2 & CYP 3 Q5)  
* **Past Appearances:** Jun 23 Q3(c), Dec 23 Q1(f), Jun 24 Q4(b), Dec 24 Q1(a), Jun 25 Q1(d), Jun 26 Q1(d)  
* **Mnemonic:** **`32` `B`its, `4` `O`ctets, `N`et + `H`ost**  
* **Exam Answer:**
  * **32-Bit Address:** Every device on an IPv4 network is uniquely identified by a 32-bit binary number.
  * **Dotted-Decimal Notation:** Divided into **four 8-bit octets** separated by dots, each ranging from `0` to `255` (e.g., `192.168.1.10`).
  * **Two-Part Hierarchy:** Split into a **Network ID** (identifies the specific network) and a **Host ID** (identifies the individual device on that network).
  * **Subnet Mask:** A 32-bit mask (e.g., `255.255.255.0`) used by routers via bitwise AND to separate the Network ID from the Host ID.

---

### 3. Explain Networking Devices (Switch, Router, Bridge, Repeater, Hub, Gateway, NIC, Modem)
* **Frequency:** 6 / 7 Papers | **Marks:** 6–10M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.7.1–1.7.8)  
* **Past Appearances:** Jun 23 Q3(a), Dec 23 Q5(b), Jun 24 Q1(f), Dec 24 Q4(a), Dec 25 Q4(b), Jun 26 Q3(a)  
* **Mnemonic:** **`R`epeater `B`oosts, `S`witch `L`ANs, `R`outer `IP`s, `G`ateway `T`ranslates**  
* **Exam Answer:**
  * **NIC (Network Interface Card):** Hardware adapter with a unique physical MAC address connecting a PC to a network.
  * **Modem:** Modulates digital signals to analog for transmission over phone/cable lines and demodulates incoming signals.
  * **Repeater:** Regenerates weak signals over long cables to extend network range without attenuation.
  * **Hub:** Multi-port repeater that broadcasts incoming packets to all connected ports (unintelligent).
  * **Bridge:** Connects two similar LAN segments and filters traffic using MAC addresses.
  * **Switch:** Intelligent multi-port bridge that forwards frames only to the specific destination MAC port.
  * **Router:** Connects different networks and forwards IP packets along the best path using routing tables.
  * **Gateway:** Connects networks using completely different protocols by performing full protocol translation.

---

### 4. Perform Number System Conversions (Decimal with Fractions ↔ Binary, Hex, Octal)
* **Frequency:** 5 / 7 Papers | **Marks:** 4–8M  
* **Textbook Ref:** Block 1, Unit 2 (Sec 2.3.1–2.3.4)  
* **Past Appearances:** Dec 23 Q1(a), Jun 24 Q1(a), Jun 25 Q1(a), Dec 25 Q1(c), Dec 25 Q5(c)  
* **Mnemonic:** **`D`ivide `I`nteger, `M`ultiply `F`raction, `G`roup `4`s**  
* **Exam Answer:**
  * **Decimal Integer → Binary:** Repeatedly divide by `2` and read remainders **bottom-to-top**.
  * **Decimal Fraction → Binary:** Repeatedly multiply the fractional part by `2`, record the integer carry (`0` or `1`) **top-to-bottom**, and stop when fraction becomes `.0` or after 4–5 bits (e.g., `(0.0125)10 = (0.00000011...)2`, `(37.25)10 = (100101.01)2`).
  * **Binary ↔ Hexadecimal:** Group binary digits in sets of **4 bits** from the binary point (`0000`=`0` to `1111`=`F`, e.g., `(FA5)16 = (1111 1010 0101)2`).
  * **Octal → Decimal:** Multiply each digit by powers of `8` (e.g., `(574)8 = 5×64 + 7×8 + 4×1 = (380)10`).

---

### 5. What is Malware / Perverse Software? Explain Types & Antivirus Identification Techniques
* **Frequency:** 5 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 2, Unit 1 (Sec 1.4) & Block 3, Unit 2 (Sec 2.5)  
* **Past Appearances:** Jun 23 Q5(a), Dec 23 Q4(d), Jun 24 Q5(c), Dec 24 Q5(d), Jun 25 Q1(e)  
* **Mnemonic:** **`V`irus `W`orm `T`rojan `S`pyware — `S`ignature & `H`euristic**  
* **Exam Answer:**
  * **Perverse Software (Malware):** Malicious code designed to disrupt, damage, or gain unauthorized access to systems.
  * **4 Key Types:**
    1. **Virus:** Attaches to executable host files and spreads when the file runs.
    2. **Worm:** Self-replicates independently across networks without needing a host program.
    3. **Trojan Horse:** Disguises itself as legitimate software while hiding a malicious backdoor.
    4. **Spyware:** Secretly monitors keystrokes, passwords, and browsing habits.
  * **Antivirus Identification Techniques:**
    1. **Signature-Based Detection:** Compares file code against a database of known virus byte patterns.
    2. **Heuristic / Behavior Analysis:** Flags suspicious actions (e.g., unauthorized registry or boot-sector edits) to catch unknown zero-day threats.

---

### 6. Explain DNS (Domain Name System) & How a URL Resolves to an IP Address
* **Frequency:** 5 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.8.3 & CYP 3 Q4)  
* **Past Appearances:** Dec 23 Q4(a), Jun 24 Q4(a), Dec 24 Q3(c), Jun 25 Q3(c), Jun 26 Q3(b)  
* **Mnemonic:** **`P`honebook: `C`ache → `R`oot → `T`LD → `A`uthoritative `IP`**  
* **Exam Answer:**
  * **Definition:** DNS is the Internet's distributed phonebook that translates human-readable domain names (like `www.ignou.ac.in`) into machine-readable IP addresses.
  * **URL Structure:** `Protocol (https://)` + `Domain Name (www.ignou.ac.in)` + `Path (/student/index.html)`.
  * **Translation Steps:**
    1. Browser checks local OS/browser **DNS cache**.
    2. If missing, queries the ISP's **Recursive DNS Resolver**.
    3. Resolver queries **Root Server** → **TLD Server** (`.in` / `.com`) → **Authoritative Name Server**.
    4. Authoritative server returns the exact IP address so the browser can establish a TCP/HTTP connection.

---

### 7. What is a Web Browser? Explain Browser Security Precautions
* **Frequency:** 5 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 3, Unit 2 (Sec 2.2.1–2.2.5)  
* **Past Appearances:** Jun 23 Q3(b), Jun 24 Q4(c), Dec 24 Q5(c), Jun 25 Q4(c), Dec 25 Q1(e)  
* **Mnemonic:** **`H`TTPS `P`adlock, `U`pdate, `C`ookies, `N`o `P`ublic `L`ogin**  
* **Exam Answer:**
  * **Web Browser:** Application software (e.g., Chrome, Firefox, Edge) that sends HTTP/HTTPS requests to web servers and renders HTML/CSS/JS pages.
  * **5 Essential Browser Security Precautions:**
    1. Verify **`HTTPS://`** and the padlock icon before entering passwords or banking details.
    2. Keep the browser and security patches updated to close vulnerabilities.
    3. Block third-party tracking **cookies** and pop-ups; clear cache on shared PCs.
    4. Never save passwords on public/shared computers and always log out completely.
    5. Avoid downloading extensions or executables from untrusted websites.

---

### 8. Explain Primary vs. Secondary Memory & Why Both RAM and Hard Disk Are Needed
* **Frequency:** 4 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.1 & CYP 1 Q2a)  
* **Past Appearances:** Jun 23 Q1(b), Jun 24 Q1(b), Dec 24 Q2(a), Dec 25 Q5(b)  
* **Mnemonic:** **`R`AM `F`ast-`V`olatile, `H`DD `S`low-`P`ermanent**  
* **Exam Answer:**
  * **Primary Memory (RAM):** Semiconductor memory accessed directly by the CPU; extremely fast (nanoseconds), expensive per bit, small capacity, and **volatile** (data lost on power off).
  * **Secondary Memory (HDD/SSD):** Magnetic/flash storage; slower (milliseconds), inexpensive per bit, massive capacity (TB), and **non-volatile** (permanent storage).
  * **Why Both Are Needed:** RAM is too expensive and volatile to store all files permanently, while HDD is too slow to feed instructions directly to a GHz CPU. Programs live permanently on HDD and load into RAM during execution.

---

### 9. Draw & Explain Von Neumann Architecture / CPU Components (ALU, CU, Registers)
* **Frequency:** 4 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 1, Unit 2 (Sec 2.1 & 2.4)  
* **Past Appearances:** Dec 23 Q1(c), Dec 25 Q4(a), Jun 26 Q2(a), Jun 26 Q4(c)  
* **Mnemonic:** **`S`tored `P`rogram: `I`nput → `CPU (CU+ALU+Reg)` ↔ `M`emory → `O`utput**  
* **Exam Answer:**
  * **Core Concept:** Both program instructions and data are stored together in the same main memory (Stored Program Concept).
  * **Components:**
    1. **Input Unit:** Converts user data into binary form.
    2. **Memory Unit:** Holds active instructions and data.
    3. **CPU:** Brain of the computer consisting of:
       * **ALU (Arithmetic Logic Unit):** Performs arithmetic (`+`, `-`, `*`, `/`) and logical comparisons (`<`, `>`, `=`).
       * **CU (Control Unit):** Fetches, decodes, and generates control signals to coordinate all units.
       * **Registers:** Ultra-fast temporary CPU storage (PC, IR, MAR, MBR, Accumulator).
    4. **Output Unit:** Converts binary results into human-readable form.

---

### 10. Explain Optical Disks (CD-ROM, WORM / CD-R, CD-RW, DVD)
* **Frequency:** 4 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.2.3 & CYP 3 Q3)  
* **Past Appearances:** Jun 23 Q5(b), Dec 23 Q5(a), Jun 25 Q5(b), Jun 26 Q1(b)  
* **Mnemonic:** **`L`aser `P`its: `ROM` `R`ead, `WORM` `O`nce, `RW` `E`rase**  
* **Exam Answer:**
  * **Working Principle:** Uses a low-power laser beam to read microscopic pits and lands on a reflective polycarbonate disc.
  * **CD-ROM:** Read-only mass-produced disc (~650–700 MB); ideal for distributing software and media.
  * **WORM / CD-R (Write Once, Read Many):** Laser burns permanent dye marks once; cannot be erased, making it ideal for archival records.
  * **CD-RW (Rewritable):** Uses phase-change alloy that can be written, erased, and rewritten thousands of times.
  * **DVD:** Uses shorter-wavelength red laser and tighter track pitch for higher capacity (**4.7 GB** single-layer up to **17 GB** dual-layer).

---

### 11. Compare Input Devices (Mouse Types, Scanner, Barcode Reader, Microphone)
* **Frequency:** 4 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 4 (Sec 4.2, 4.4, 4.5)  
* **Past Appearances:** Jun 23 Q1(a), Jun 23 Q2(c), Dec 23 Q4(b), Jun 24 Q2(a)  
* **Mnemonic:** **`M`ouse `P`oints, `S`canner `I`mages, `B`arcode `L`ines, `M`ic `S`ound**  
* **Exam Answer:**
  * **Mouse (Pointing Device):** Controls GUI cursor; types include **Mechanical** (rolling ball), **Optical** (LED/laser sensor), and **Wireless/Cordless** (RF/Bluetooth).
  * **Scanner:** Optically captures printed text/images and converts them into digital bitmaps (Flatbed, Handheld).
  * **Barcode Reader:** Uses a laser beam to scan alternating thick/thin black bars and convert them into product IDs for retail/inventory.
  * **Microphone:** Acoustic-to-electric transducer converting voice/sound waves into digital audio signals.

---

### 12. Compare Impact vs. Non-Impact Printers (Dot Matrix, Inkjet, Laser)
* **Frequency:** 4 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 4 (Sec 4.8.1 & CYP 4 Q2)  
* **Past Appearances:** Jun 23 Q4(b), Dec 24 Q4(c), Jun 25 Q5(a), Jun 26 Q5(a)  
* **Mnemonic:** **`I`mpact `S`trikes `R`ibbon (`D`ot), `N`on-`I`mpact `S`prays/`T`oner (`I`nk/`L`aser)**  
* **Exam Answer:**
  * **Impact Printers:** Print head physically strikes an ink ribbon against paper; noisy, low graphics quality, can print carbon copies. Example: **Dot Matrix Printer** (50–400 cps, cheap per page).
  * **Non-Impact Printers:** Print without physical contact; quiet, fast, high resolution.
    * **Inkjet Printer:** Sprays microscopic liquid ink droplets through nozzles; great for low-volume color printing.
    * **Laser Printer:** Uses a laser beam, photoconductive drum, and heated toner powder; fastest (10–200 ppm) and sharpest text quality.

---

### 13. Explain Utility Software (Disk Defragmenter, CHKDSK, Compression, System Restore)
* **Frequency:** 4 / 7 Papers | **Marks:** 4–10M  
* **Textbook Ref:** Block 1, Unit 5 (Sec 5.4.2 & CYP 2 Q4–5)  
* **Past Appearances:** Dec 23 Q5(e), Jun 24 Q2(d), Jun 25 Q4(b), Dec 25 Q2(b)  
* **Mnemonic:** **`D`efrag `C`ontiguous, `CHKDSK` `E`rrors, `Z`ip `S`hrinks, `R`estore `R`olls-Back**  
* **Exam Answer:**
  * **Disk Defragmenter:** Rearranges scattered file fragments into contiguous disk sectors to reduce head movement and speed up file access.
  * **CHKDSK (`chkdsk E: /f /r`):** Scans disk volumes for file-system errors (`/f`) and locates bad sectors to recover readable data (`/r`).
  * **Data Compression (ZIP/RAR):** Encodes files using fewer bits to save disk space and speed up email/network transfer.
  * **System Restore:** Rolls back system files, registry settings, and drivers to an earlier restore point without deleting personal documents.

---

### 14. Explain Client-Server Architecture (2-Tier, 3-Tier, Advantages & Challenges)
* **Frequency:** 4 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 2, Unit 1 (Sec 1.3.1.3)  
* **Past Appearances:** Jun 23 Q4(c), Dec 23 Q2(b), Jun 24 Q4(d), Dec 24 Q2(c)  
* **Mnemonic:** **`C`lient `R`equests, `S`erver `P`rocesses; `3`-`T`ier = `UI` + `A`pp + `DB`**  
* **Exam Answer:**
  * **Concept:** Splits workload between **Clients** (front-end workstations requesting services) and **Servers** (back-end machines managing databases/logic).
  * **2-Tier vs. 3-Tier:** 2-Tier connects clients directly to a database server; **3-Tier** inserts a middle **Application/Business Logic Server** between the UI Client and Database Server for better scalability and security.
  * **Advantages:** Centralized backup/security, reduced network traffic (only query results travel, not whole files).
  * **Challenges:** Server failure creates a single point of failure; higher hardware and admin cost.

---

### 15. Compare Compiler, Interpreter, Assembler & Linker
* **Frequency:** 4 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 2, Unit 3 (Sec 3.5.1–3.5.4)  
* **Past Appearances:** Dec 23 Q3(c), Jun 25 Q4(a), Dec 25 Q1(a)(ii) & Q1(g), Jun 26 Q1(a)(ii)  
* **Mnemonic:** **`C`ompiler `W`hole, `I`nterpreter `L`ine, `A`ssembler `M`nemonic, `L`inker `J`oins**  
* **Exam Answer:**
  * **Compiler:** Translates the entire high-level program into an executable object file at once; lists all syntax errors together; fast execution (e.g., `gcc`, `javac`).
  * **Interpreter:** Translates and executes high-level code **line-by-line**; stops at the first error; slower runtime but ideal for debugging (e.g., Python).
  * **Assembler:** Converts low-level assembly mnemonics (`MOV`, `ADD`) into binary machine code.
  * **Linker:** Combines compiled object modules with system library routines into a single executable file.

---

### 16. Explain Open Source Software (OSD Criteria, Advantages & Examples)
* **Frequency:** 4 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 2, Unit 4 (Sec 4.2 & CYP 1 Q2)  
* **Past Appearances:** Jun 23 Q1(d), Dec 23 Q2(d), Jun 24 Q5(b), Dec 24 Q5(a)  
* **Mnemonic:** **`F`ree `S`ource, `M`odify, `R`edistribute, `N`o `V`endor `L`ock**  
* **Exam Answer:**
  * **Definition:** Software distributed with its human-readable source code under licenses (like GPL) allowing anyone to inspect, modify, and redistribute it.
  * **OSD Criteria:** Free redistribution, accessible source code, permission for derived works, and no discrimination against users or fields of endeavor.
  * **Advantages:** Zero licensing cost, rapid community bug fixes, high security transparency, and zero vendor lock-in.
  * **Examples:** Linux (Ubuntu), LibreOffice, Apache HTTP Server, MySQL, Python, GCC.

---

### 17. Draw & Explain Network Topologies (Bus, Ring, Star, Tree)
* **Frequency:** 4 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.4.1–1.4.4 & CYP 2 Q1)  
* **Past Appearances:** Jun 23 Q2(b), Dec 23 Q3(a), Jun 24 Q2(e), Dec 24 Q2(b)  
* **Mnemonic:** **`B`us `B`ackbone, `R`ing `T`oken, `S`tar `H`ub, `T`ree `H`ierarchy**  
* **Exam Answer:**
  * **Bus Topology:** All nodes attach to a single backbone cable with terminators; cheap, but a backbone break brings down the entire network.
  * **Ring Topology:** Nodes connect in a closed loop where data travels in one direction via a token; equal access, but one broken node/cable halts the ring.
  * **Star Topology:** Every node connects via a dedicated cable to a central **Switch/Hub**; easy to troubleshoot and one cable failure affects only one PC, but central switch failure stops all traffic.
  * **Tree Topology:** Hierarchical combination of multiple Star networks connected to a linear Bus backbone; ideal for large campuses.

---

### 18. Explain E-Learning (Definition, Features, Advantages & Tools)
* **Frequency:** 4 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 3, Unit 3 (Sec 3.2 & CYP 1 Q1–3)  
* **Past Appearances:** Jun 23 Q3(d), Dec 23 Q5(c), Jun 25 Q2(d), Jun 26 Q3(d)  
* **Mnemonic:** **`A`nytime `A`nywhere, `S`elf-`P`aced, `M`ultimedia, `LMS`**  
* **Exam Answer:**
  * **Definition:** Delivery of education, training, and assessment electronically over the Internet using Learning Management Systems (like Moodle or IGNOU eGyanKosh).
  * **Key Advantages:**
    1. **Anytime, Anywhere Access:** Removes geographical and time barriers.
    2. **Self-Paced Learning:** Learners can replay recorded lectures and review modules at their own speed.
    3. **Rich Multimedia & Interactivity:** Combines video, simulations, discussion forums, and instant self-assessment quizzes.
    4. **Cost-Effective & Scalable:** Eliminates travel and physical classroom overhead.

---

### 19. What is a Wiki? Explain Its Characteristics & Uses
* **Frequency:** 4 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 3, Unit 3 (Sec 3.3 & CYP 1 Q4)  
* **Past Appearances:** Dec 23 Q3(d), Jun 24 Q5(d), Dec 24 Q4(d), Jun 26 Q5(d)  
* **Mnemonic:** **`C`ollaborative `W`eb, `E`dit `B`rowser, `V`ersion `H`istory, `H`yperlinks**  
* **Exam Answer:**
  * **Definition:** A collaborative website (e.g., Wikipedia) that allows any authorized user to create, edit, and link web pages directly from a browser without knowing HTML.
  * **Key Characteristics:**
    1. **Open Collaborative Editing:** Multiple users co-author and refine content together.
    2. **Revision / Edit History:** Tracks every change with timestamps and allows one-click rollback if vandalism or errors occur.
    3. **Simple Markup & Internal Hyperlinks:** Easy linking between related topic pages.
  * **Uses:** Online encyclopedias, project documentation, team knowledge bases, and collaborative study notes.

---

### 20. Explain Online Collaboration Tools & Social Networking Precautions
* **Frequency:** 4 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 3, Unit 3 (Sec 3.4 & 3.5)  
* **Past Appearances:** Jun 23 Q5(d), Jun 24 Q3(c), Jun 25 Q3(d), Jun 26 Q5(c)  
* **Mnemonic:** **`S`hare `R`eal-`T`ime (`D`ocs/`Z`oom); `P`rivacy `S`ettings & `N`o `O`versharing**  
* **Exam Answer:**
  * **Online Collaboration Tools:** Web platforms enabling distributed teams to co-edit documents, share files, and hold virtual meetings in real time (e.g., Google Docs, Zoho Office, Zoom, Volunteer Computing like SETI@home).
  * **Social Networking Precautions:**
    1. Configure strict **privacy settings** so only trusted connections see posts.
    2. Never post sensitive personal info (address, phone number, bank details, travel plans).
    3. Beware of phishing links, fake profiles, and malware shared via direct messages.

---

## ⚡ Tier 2: High-Yield Questions (Appeared in 3 of 7 Papers)

### 21. Explain the 5 Generations of Computers
* **Frequency:** 3 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 1 (Sec 1.3 & CYP 1 Q2)  
* **Past Appearances:** Dec 23 Q2(a), Jun 24 Q1(d), Jun 26 Q1(c)  
* **Mnemonic:** **`V`acuum `T`ubes `I`n `M`y `A`I** *(Vacuum Tubes → Transistors → ICs → Microprocessors → AI)*  
* **Exam Answer:**
  1. **1st Gen (1940s–1956):** **Vacuum Tubes**; massive size, high heat/power, machine language (e.g., ENIAC).
  2. **2nd Gen (1956–1963):** **Transistors**; smaller, faster, lower power, assembly/early high-level languages (COBOL, FORTRAN).
  3. **3rd Gen (1964–1971):** **Integrated Circuits (ICs)**; silicon chips with multiple transistors, keyboard/monitor I/O, OS introduced.
  4. **4th Gen (1971–Present):** **Microprocessors (VLSI)**; entire CPU on one chip, birth of PCs, GUI, and networking.
  5. **5th Gen (Present & Beyond):** **ULSI & Artificial Intelligence (AI)**; parallel processing, natural language processing, machine learning.

---

### 22. Compare Cache Memory vs. Main Memory (RAM)
* **Frequency:** 3 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.3)  
* **Past Appearances:** Dec 23 Q3(b), Dec 24 Q1(b), Jun 25 Q2(a)  
* **Mnemonic:** **`C`ache = `SRAM` `B`uffer (`L1/L2`), `M`ain = `DRAM` `B`ulk**  
* **Exam Answer:**
  * **Purpose:** Cache is a tiny, ultra-fast buffer between CPU registers and RAM that holds frequently used instructions/data to eliminate CPU wait states.
  * **Technology:** Cache uses expensive **SRAM** (flip-flops, no refresh needed); Main Memory uses cheaper **DRAM** (capacitors, needs constant refreshing).
  * **Speed & Size:** Cache operates at near-CPU speed (`0.5–2 ns`, KB to a few MB); Main Memory is slower (`50–70 ns`, GBs).

---

### 23. Explain Magnetic Disk Organization (Tracks, Sectors, Cylinders) & Access Time
* **Frequency:** 3 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.2.2 & CYP 2 Q9)  
* **Past Appearances:** Dec 23 Q4(c), Jun 24 Q2(c), Jun 25 Q1(b)  
* **Mnemonic:** **`T`rack `R`ing, `S`ector `P`ie, `C`ylinder `S`tack; `A`ccess = `S`eek + `L`atency**  
* **Exam Answer:**
  * **Tracks:** Concentric circular rings on a magnetic platter surface.
  * **Sectors:** Pie-shaped subdivisions of a track (typically 512 bytes or 4 KB each)—the smallest addressable storage unit.
  * **Cylinder:** Set of vertically aligned tracks of the same diameter across all platter surfaces in a disk pack.
  * **Access Time Formula:** $\text{Access Time} = \text{Seek Time} + \text{Latency Time} + \text{Transfer Time}$
    * **Seek Time:** Time to move the R/W head to the target track.
    * **Latency (Rotational Delay):** Time for the target sector to spin under the R/W head (average = half of one rotation).

---

### 24. Draw & Explain the Memory Hierarchy
* **Frequency:** 3 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.3 & CYP 3 Q4)  
* **Past Appearances:** Jun 23 Q1(c), Jun 25 Q3(a), Dec 25 Q2(a)  
* **Mnemonic:** **`R`egister → `C`ache → `RAM` → `D`isk → `T`ape** *(Top: Fast/Expensive/Small; Bottom: Slow/Cheap/Huge)*  
* **Exam Answer:**
  * **Goal:** Achieve the fastest possible average access speed at the lowest cost per bit using the principle of locality.
  * **Pyramid (Top to Bottom):**
    1. **CPU Registers** (Fastest, smallest, highest cost/bit)
    2. **Cache Memory (L1/L2/L3)**
    3. **Main Memory (RAM)**
    4. **Secondary Storage (SSD / Magnetic Hard Disk)**
    5. **Tertiary/Archival Storage (Magnetic Tape / Optical)** (Slowest, largest capacity, lowest cost/bit).

---

### 25. Explain Flowcharts & Write Standard Loop Algorithms / Flowcharts
* **Frequency:** 3 / 7 Papers | **Marks:** 6–7M  
* **Textbook Ref:** Block 2, Unit 3 (Sec 3.4.2)  
* **Past Appearances:** Jun 24 Q3(c), Jun 25 Q3(b), Dec 25 Q3(a)  
* **Mnemonic:** **`O`val `S`tart, `P`arallelogram `I/O`, `R`ectangle `P`rocess, `D`iamond `D`ecision**  
* **Exam Answer:**
  * **Flowchart:** Visual diagram of step-by-step program logic using standardized symbols: **Oval** (Start/Stop), **Parallelogram** (Input/Output), **Rectangle** (Processing/Assignment), **Diamond** (Decision/Loop condition), and **Arrows** (Flow lines).
  * **Standard Loop Pattern (e.g., Sum of numbers 101 to 200):**
    1. `Start` → Initialize `Sum = 0`, `N = 101`.
    2. Decision Diamond: Is `N <= 200`?
    3. If **Yes**: `Sum = Sum + N`, `N = N + 1`, loop back to Decision.
    4. If **No**: `Print Sum` → `Stop`.

---

### 26. Explain Software Project Management & Role of a Project Manager
* **Frequency:** 3 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 2, Unit 4 (Sec 4.3)  
* **Past Appearances:** Jun 23 Q2(a), Jun 25 Q4(d), Jun 26 Q4(a)  
* **Mnemonic:** **`P`lan, `S`chedule (`G`antt), `A`llocate, `M`onitor `M`ilestones, `R`isk**  
* **Exam Answer:**
  * **Role of Project Manager:** Ensures a software project is delivered on time, within budget, and meeting quality specifications.
  * **Key Activities:**
    1. **Project Planning & Scope Definition:** Breaks work into manageable modules (Work Breakdown Structure).
    2. **Scheduling:** Estimates task durations and builds **Gantt Charts / PERT** timelines.
    3. **Resource Allocation:** Assigns developers, hardware, and budget to tasks without overloading staff.
    4. **Monitoring & Milestone Tracking:** Tracks actual progress against baseline checkpoints and mitigates technical or schedule risks early.

---

### 27. Explain MS Word Advanced Features (Mail Merge, Tables, Styles, Header/Footer)
* **Frequency:** 3 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 2, Unit 4 (Sec 4.4.1)  
* **Past Appearances:** Dec 23 Q5(d), Jun 25 Q5(c), Jun 26 Q5(b)  
* **Mnemonic:** **`M`ail `M`erge = `M`ain `D`oc + `D`ata `S`ource → `M`erged**  
* **Exam Answer:**
  * **Mail Merge:** Automates sending personalized letters/certificates to hundreds of recipients by combining a **Main Document** (template text with merge fields like `<<Name>>`) with a **Data Source** (Excel/table of recipient records) to generate individualized output documents.
  * **Tables:** Structures comparative data in rows and columns with cell merging, borders, and auto-fit formatting.
  * **Styles & Header/Footer:** Styles enforce consistent heading typography and enable automatic Table of Contents generation; Headers/Footers repeat page numbers and titles across all pages.

---

### 28. Explain MS Excel Features (Formulas, Functions, Cell Referencing, Charts, Protection)
* **Frequency:** 3 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 2, Unit 4 (Sec 4.4.2)  
* **Past Appearances:** Jun 23 Q5(c), Jun 24 Q5(a), Jun 25 Q2(e)  
* **Mnemonic:** **`R`elative `A1`, `A`bsolute `$A$1`, `F`unctions (`SUM/IF`), `C`harts**  
* **Exam Answer:**
  * **Formulas & Functions:** Formulas start with `=` (e.g., `=B2+C2`); Functions are built-in routines like `=SUM(B2:B10)`, `=AVERAGE()`, and `=IF(D2>=40,"Pass","Fail")`.
  * **Cell Referencing:**
    * **Relative (`A1`):** Adjusts automatically when copied across rows/columns.
    * **Absolute (`$A$1`):** Locks row and column using `$` signs so fixed rates/thresholds never shift when copied.
  * **Charts & Worksheet Protection:** Charts (Bar, Line, Pie) visualize trends; Sheet Protection locks formulas with a password to prevent accidental edits.

---

### 29. Draw & Explain the OSI 7-Layer Reference Model
* **Frequency:** 3 / 7 Papers | **Marks:** 6–8M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.6)  
* **Past Appearances:** Jun 24 Q2(f), Jun 25 Q1(c), Jun 26 Q2(b)  
* **Mnemonic:** **`A`ll `P`eople `S`eem `T`o `N`eed `D`ata `P`rocessing** *(Top 7 → Bottom 1)*  
* **Exam Answer:**
  1. **Layer 7 – Application:** End-user network services (HTTP, SMTP, FTP, DNS).
  2. **Layer 6 – Presentation:** Data translation, encryption (SSL/TLS), and compression.
  3. **Layer 5 – Session:** Establishes, maintains, and terminates communication sessions.
  4. **Layer 4 – Transport:** End-to-end reliable delivery, segmentation, and flow control (TCP/UDP).
  5. **Layer 3 – Network:** Logical IP addressing and packet routing across networks (Routers).
  6. **Layer 2 – Data Link:** Framing, physical MAC addressing, and error detection (Switches).
  7. **Layer 1 – Physical:** Transmits raw binary bits (`0`s and `1`s) over cables or radio waves.

---

### 30. Explain TCP/IP Protocol Suite & Its 4 Layers
* **Frequency:** 3 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.6 & CYP 3 Q3)  
* **Past Appearances:** Dec 23 Q1(e), Dec 24 Q2(d), Dec 25 Q1(d)  
* **Mnemonic:** **`A`pplication, `T`ransport (`TCP/UDP`), `I`nternet (`IP`), `N`etwork `A`ccess**  
* **Exam Answer:**
  * **Role:** The practical 4-layer protocol suite powering the Internet.
  * **4 Layers:**
    1. **Application Layer:** Combines OSI Layers 5–7 (HTTP, DNS, SMTP, FTP).
    2. **Transport Layer:** **TCP** (connection-oriented, reliable, ordered delivery) and **UDP** (connectionless, fast streaming).
    3. **Internet Layer:** **IP** handles logical addressing and routing of packets across interconnected networks.
    4. **Network Access (Link) Layer:** Handles physical hardware transmission (Ethernet, Wi-Fi).

---

### 31. Compare Guided vs. Unguided Transmission Media
* **Frequency:** 3 / 7 Papers | **Marks:** 6M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.3.1–1.3.2)  
* **Past Appearances:** Jun 23 Q1(e), Dec 24 Q4(b), Jun 25 Q2(c)  
* **Mnemonic:** **`G`uided = `W`ires (`T`wisted/`C`oax/`F`iber); `U`nguided = `W`ireless (`R`adio/`M`icro/`I`R)**  
* **Exam Answer:**
  * **Guided Media (Wired):** Signals travel along a physical conductor.
    * **Twisted Pair (UTP/STP):** Pairs of insulated copper wires twisted to reduce crosstalk; cheap, used in Ethernet LANs.
    * **Optical Fiber:** Glass core transmitting light pulses; immune to electromagnetic interference, highest bandwidth, longest distance.
  * **Unguided Media (Wireless):** Broadcasts electromagnetic waves through air/space.
    * **Radio Waves:** Omnidirectional, penetrates walls; used for Wi-Fi and FM radio.
    * **Microwaves:** High-frequency, line-of-sight directional beams; used for cellular towers and satellite links.

---

### 32. Explain Search Engines & How They Work (Crawling, Indexing, Ranking)
* **Frequency:** 3 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 3, Unit 2 (Sec 2.3)  
* **Past Appearances:** Dec 23 Q4(e), Jun 25 Q3(e), Dec 25 Q4(c)  
* **Mnemonic:** **`C`rawl (`S`pider) → `I`ndex (`D`atabase) → `R`ank (`R`esults)**  
* **Exam Answer:**
  * **Definition:** A web-based software tool (e.g., Google, Bing) that locates relevant web pages matching user keywords.
  * **3-Stage Working Process:**
    1. **Web Crawling:** Automated bots (**Spiders/Crawlers**) follow hyperlinks across websites to discover new and updated pages.
    2. **Indexing:** Extracted keywords, titles, and metadata are parsed and stored in a massive searchable index database.
    3. **Searching & Ranking:** When a user enters a query, ranking algorithms score matching pages by relevance, keywords, and link authority to display ordered results.

---

### 33. Explain Browser Cookies (Purpose, Types & Privacy Concerns)
* **Frequency:** 3 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 3, Unit 2 (Sec 2.2.4 & CYP 1)  
* **Past Appearances:** Jun 23 Q1(f), Dec 24 Q5(b), Dec 25 Q1(a)(iii)  
* **Mnemonic:** **`S`mall `T`ext `F`ile: `S`ession/`L`ogin/`C`art vs. `T`hird-`P`arty `T`racking**  
* **Exam Answer:**
  * **Definition:** A small text file stored by a web server on the user's browser to remember state information across stateless HTTP sessions.
  * **Uses:** Keeps users logged in, remembers shopping cart items, and stores site preferences.
  * **Session vs. Persistent Cookies:** Session cookies expire when the browser closes; Persistent cookies stay until an expiry date.
  * **Privacy Concern:** **Third-party tracking cookies** follow users across multiple websites to build behavioral ad profiles.

---

### 34. Explain Blogs & Precautions for Creating/Maintaining a Blog
* **Frequency:** 3 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 3, Unit 3 (Sec 3.6 & CYP 2 Q3)  
* **Past Appearances:** Jun 23 Q4(d), Jun 25 Q4(e), Dec 25 Q5(d)  
* **Mnemonic:** **`R`everse-`C`hronological `J`ournal; `C`opyright, `M`oderate, `P`rivacy**  
* **Exam Answer:**
  * **Blog (Weblog):** An informational website or online journal displaying posts in **reverse-chronological order** (newest first) with reader comment sections (e.g., WordPress, Blogger).
  * **Precautions:**
    1. Respect **copyright**—cite sources and use licensed images.
    2. Enable **comment moderation** to filter spam and abusive remarks.
    3. Avoid publishing private personal/financial details or defamatory claims.

---

## 📌 Tier 3: Medium-Frequency Questions (Appeared in 2 of 7 Papers)

### 35. Explain ASCII vs. Unicode Character Encoding
* **Frequency:** 2 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 1, Unit 2 (Sec 2.3.5 & CYP 2 Q7–8)  
* **Past Appearances:** Jun 24 Q1(c), Dec 25 Q3(b)  
* **Mnemonic:** **`ASCII` = `7`-`B`it `E`nglish (`128`); `U`nicode = `U`niversal `W`orld (`UTF-8`)**  
* **Exam Answer:**
  * **ASCII:** 7-bit encoding representing $2^7 = 128$ characters (English uppercase/lowercase letters, digits `0–9`, punctuation, control codes). Insufficient for non-English scripts.
  * **Unicode:** Universal character encoding standard (16/32-bit, commonly **UTF-8**) supporting over 100,000 characters across almost all world languages and symbols.

---

### 36. Compare ROM, PROM, EPROM, and EEPROM
* **Frequency:** 2 / 7 Papers | **Marks:** 5–7M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.2.1 & CYP 2 Q7)  
* **Past Appearances:** Dec 24 Q3(a), Jun 26 Q4(b)  
* **Mnemonic:** **`M`ask `ROM`, `B`urn `PROM`, `UV` `EPROM`, `E`lectric `EEPROM`**  
* **Exam Answer:**
  * **ROM (Mask ROM):** Non-volatile memory programmed permanently during chip manufacturing; cannot be erased.
  * **PROM (Programmable ROM):** Manufactured blank; user can program it **once** using a PROM programmer.
  * **EPROM (Erasable PROM):** Can be erased completely by exposing its quartz window to **ultraviolet (UV) light** and reprogrammed.
  * **EEPROM (Electrically Erasable PROM):** Can be erased and rewritten byte-by-byte using **electrical signals** without removing the chip (basis of Flash memory).

---

### 37. Explain Winchester Disk & Magnetic Tape Storage / Numericals
* **Frequency:** 2 / 7 Papers | **Marks:** 3–6M  
* **Textbook Ref:** Block 1, Unit 3 (Sec 3.2.2)  
* **Past Appearances:** Dec 24 Q1(c), Dec 24 Q5(e), Jun 25 Q5(e), Jun 26 Q1(e)  
* **Mnemonic:** **`W`inchester = `S`ealed `P`latters; `T`ape = `S`equential `L`ength × `D`ensity**  
* **Exam Answer:**
  * **Winchester Disk:** A sealed, dust-free hard disk unit housing non-removable rigid platters and aerodynamic read/write heads flying micro-inches above the surface.
  * **Magnetic Tape:** Sequential-access archival medium; capacity = $\text{Tape Length} \times \text{Recording Density}$ (e.g., $4000\text{ ft} \times 12\text{ in/ft} \times 1200\text{ BPI} = 57,600,000\text{ bytes}$).

---

### 38. Explain Computer Ports (Serial, Parallel, USB, SCSI)
* **Frequency:** 2 / 7 Papers | **Marks:** 5–6M  
* **Textbook Ref:** Block 1, Unit 4 (Sec 4.3)  
* **Past Appearances:** Dec 23 Q2(c), Dec 24 Q1(e)  
* **Mnemonic:** **`S`erial `1`-`B`it, `P`arallel `8`-`B`its, `USB` `P`lug-`P`lay, `SCSI` `D`aisy-`C`hain**  
* **Exam Answer:**
  * **Serial Port:** Transmits data **1 bit at a time** over a single wire; used for long-distance modems and industrial devices.
  * **Parallel Port:** Transmits **8 bits (1 byte) simultaneously** over 8 parallel lines; faster over short distances, historically used for printers.
  * **USB (Universal Serial Bus):** High-speed plug-and-play hot-swappable port supporting up to 127 devices and power delivery.
  * **SCSI (Small Computer System Interface):** High-speed parallel bus used to daisy-chain servers, hard drives, and scanners.

---

### 39. Compare CRT, LCD, and LED Monitors
* **Frequency:** 2 / 7 Papers | **Marks:** 6M  
* **Textbook Ref:** Block 1, Unit 4 (Sec 4.7.1–4.7.4)  
* **Past Appearances:** Jun 23 Q4(a), Dec 24 Q3(b)  
* **Mnemonic:** **`CRT` `E`lectron `G`un (`B`ulky), `LCD` `L`iquid `C`rystal, `LED` `D`iode `B`acklight**  
* **Exam Answer:**
  * **CRT (Cathode Ray Tube):** Fires electron beams onto a phosphor-coated glass screen; bulky, heavy, high power consumption, emits radiation.
  * **LCD (Liquid Crystal Display):** Uses liquid crystals sandwiched between polarized glass lit by fluorescent (CCFL) backlights; thin, lightweight, low power.
  * **LED (Light Emitting Diode):** An LCD panel backlit by semiconductor LEDs instead of CCFLs; thinner, brighter, higher contrast, and lowest power consumption.

---

### 40. What is a Proxy Server? Explain Its Uses
* **Frequency:** 2 / 7 Papers | **Marks:** 3–4M  
* **Textbook Ref:** Block 1, Unit 5 (Sec 5.6.3)  
* **Past Appearances:** Jun 23 Q2(d), Dec 24 Q3(d)  
* **Mnemonic:** **`M`iddleman `S`erver: `C`aches `P`ages, `F`ilters `S`ites, `H`ides `IP`**  
* **Exam Answer:**
  * **Definition:** An intermediary server sitting between client computers and the external Internet.
  * **Key Functions:**
    1. **Web Caching:** Stores frequently requested web pages locally to save bandwidth and speed up access.
    2. **Content Filtering:** Blocks unauthorized websites in offices/colleges.
    3. **Anonymity & Security:** Masks internal client IP addresses from external servers.

---

### 41. Explain Software Licensing Evolution & Types of Software Licenses
* **Frequency:** 2 / 7 Papers | **Marks:** 6–9M  
* **Textbook Ref:** Block 2, Unit 1 (Sec 1.3.4.1)  
* **Past Appearances:** Jun 23 Q2(e), Dec 24 Q2(e)  
* **Mnemonic:** **`P`roprietary, `S`hareware, `F`reeware, `O`pen `S`ource, `S`ubscription**  
* **Exam Answer:**
  * **Proprietary / Commercial License:** Paid license restricting copying, modification, and source code access (e.g., MS Windows).
  * **Shareware:** Free trial for a limited time or feature set; requires payment to unlock full features.
  * **Freeware:** Free to download and use permanently, but source code remains closed (e.g., Adobe Reader).
  * **Open Source (GPL/MIT):** Source code is open to view, modify, and redistribute.
  * **Subscription / SaaS (Pay-per-use):** Cloud software billed monthly/annually per user (e.g., Office 365).

---

### 42. Explain Cloud Computing & Software as a Service (SaaS)
* **Frequency:** 2 / 7 Papers | **Marks:** 4–6M  
* **Textbook Ref:** Block 2, Unit 1 (Sec 1.3.1.4 & CYP Q3)  
* **Past Appearances:** Jun 23 Q2(f), Dec 25 Q2(d)  
* **Mnemonic:** **`O`n-`D`emand `I`nternet `R`esources: `IaaS`, `PaaS`, `SaaS`**  
* **Exam Answer:**
  * **Cloud Computing:** On-demand delivery of computing power, storage, and applications over the Internet with pay-as-you-go pricing.
  * **SaaS (Software as a Service):** Ready-to-use applications hosted on cloud servers and accessed directly via a web browser without local installation (e.g., Google Docs, Gmail, Salesforce).

---

### 43. Compare Batch Processing vs. Multiprogramming Operating Systems
* **Frequency:** 2 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 2, Unit 2 (Sec 2.4 & CYP 1 Q2)  
* **Past Appearances:** Dec 23 Q1(b), Jun 25 Q5(d)  
* **Mnemonic:** **`B`atch `G`roups `J`obs (`CPU` `I`dle); `M`ultiprogramming `K`eeps `CPU` `B`usy**  
* **Exam Answer:**
  * **Batch Processing:** Similar jobs are collected into a batch and executed sequentially without user interaction; CPU sits idle during slow I/O operations.
  * **Multiprogramming:** Multiple programs reside in RAM simultaneously; whenever one program waits for I/O, the OS switches the CPU to another ready program, maximizing CPU utilization.

---

### 44. Explain Programming Elements (Data Types, Arrays, Subroutines, Expressions, Library Functions)
* **Frequency:** 2 / 7 Papers | **Marks:** 6–10M  
* **Textbook Ref:** Block 2, Unit 3 (Sec 3.4.1 & 3.4.3)  
* **Past Appearances:** Jun 24 Q3(b), Dec 25 Q4(d)  
* **Mnemonic:** **`D`ata `T`ype, `1D` `A`rray, `E`xpression, `S`ubroutine, `L`ibrary**  
* **Exam Answer:**
  * **Data Types:** Define the kind of data a variable holds and its memory size (`int`, `float`, `char`).
  * **1D Array:** Contiguous collection of elements of the same data type accessed via a single index (e.g., `marks[5]`).
  * **Expression:** Combination of variables, constants, and operators evaluated to a single value (e.g., `a + b * 2`).
  * **Subroutine / Function:** Named reusable code block performing a specific sub-task.
  * **Library Functions:** Pre-written standard routines provided by the language (e.g., `sqrt()`, `printf()`).

---

### 45. Compare LAN vs. WAN & Explain Internet Access Methods
* **Frequency:** 2 / 7 Papers | **Marks:** 4–5M  
* **Textbook Ref:** Block 3, Unit 1 (Sec 1.5.3) & Block 1, Unit 5 (Sec 5.6.2)  
* **Past Appearances:** Jun 24 Q1(e), Jun 26 Q2(d)  
* **Mnemonic:** **`LAN` = `B`uilding/`E`thernet; `WAN` = `C`ountries/`I`nternet**  
* **Exam Answer:**
  * **LAN (Local Area Network):** Covers a small area (room, office, campus); high speed (100 Mbps–10 Gbps), privately owned, low error rate (Ethernet/Wi-Fi).
  * **WAN (Wide Area Network):** Spans cities, countries, or continents; connects multiple LANs via leased lines, fiber, or satellites (e.g., the Internet).
  * **Internet Access Methods:** **Dial-up** (slow, phone line + modem) vs. **Broadband / Direct** (always-on high-speed DSL, Cable, or Fiber-optic).

---

### 46. Explain Email Folders (Inbox, Outbox, Sent, Drafts, Trash, Spam)
* **Frequency:** 2 / 7 Papers | **Marks:** 4M  
* **Textbook Ref:** Block 3, Unit 2 (Sec 2.4)  
* **Past Appearances:** Dec 24 Q3(e), Dec 25 Q3(c)  
* **Mnemonic:** **`I`nbox `R`eceived, `O`utbox `Q`ueued, `S`ent `D`elivered, `D`rafts `U`nfinished**  
* **Exam Answer:**
  * **Inbox:** Stores incoming emails received from senders.
  * **Outbox:** Temporarily holds outgoing emails queued for delivery while offline or sending.
  * **Sent:** Keeps copies of messages successfully transmitted.
  * **Drafts:** Saves unfinished messages for later editing and sending.
  * **Spam / Junk:** Filters unsolicited bulk or phishing emails.
  * **Trash / Deleted Items:** Temporarily holds deleted messages before permanent removal.

---

## 🧩 Tier 4: Recent / One-Off Exam Questions (2024–2026 Papers)

### 47. Design a Relational Database (Tables, Fields, Primary Keys & Relationships)
* **Frequency:** 1 / 7 Papers (Also in 2026–27 Assignment Q2c) | **Marks:** 8M  
* **Textbook Ref:** Block 2, Unit 4 (Sec 4.4.3)  
* **Past Appearances:** Jun 24 Q1(g)  
* **Mnemonic:** **`T`able = `E`ntity, `PK` = `U`nique `ID`, `FK` = `L`inks `T`ables**  
* **Exam Answer:**
  * **Tables & Fields:** Organize entities into normalized tables with typed columns (e.g., `Book(Book_ID, Title, Author)`, `Member(Member_ID, Name)`, `Issue(Issue_ID, Book_ID, Member_ID, Due_Date)`).
  * **Primary Key (PK):** Uniquely identifies every row in a table (`Book_ID`, `Member_ID`)—cannot be NULL or duplicate.
  * **Foreign Key (FK) & Relationships:** `Book_ID` in the `Issue` table acts as a Foreign Key linking to `Book`, creating a **One-to-Many (1:N)** relationship.

---

### 48. Explain Storage Capacity & Data Transfer Speed Numericals
* **Frequency:** 2 / 7 Papers | **Marks:** 4–8M  
* **Textbook Ref:** Block 1, Unit 3 (Table 3.4 & Sec 3.2.2)  
* **Past Appearances:** Jun 24 Q2(b), Jun 26 Q3(c)  
* **Mnemonic:** **`1` `MB` = $2^{20}$ (`1,048,576`) `B`ytes; `1` `B`yte = `8` `B`its**  
* **Exam Answer:**
  * **Disk Pack Capacity:** $\text{Surfaces} \times \text{Tracks/Surface} \times \text{Sectors/Track} \times \text{Bytes/Sector}$ (e.g., $16 \times 4096 \times 512 \times 512 = 16\text{ GB}$).
  * **Transfer Speed Conversion:** Multiply Terabytes by $8$ to convert Bytes to **Bits**, then divide by total seconds ($24\text{ hrs} = 86,400\text{ s}$) to get **Mbps**.

---

### 49. Explain 20-Bit Machine Instruction Format & Encoding
* **Frequency:** 1 / 7 Papers | **Marks:** 6M  
* **Textbook Ref:** Block 1, Unit 2 (Sec 2.4.1)  
* **Past Appearances:** Dec 25 Q1(b)  
* **Mnemonic:** **`O`pcode (`4` bits) + `O`perand 1 (`8` bits) + `O`perand 2 (`8` bits) = `20` bits**  
* **Exam Answer:**
  * **Instruction Format:** A machine instruction tells the CPU what operation to perform (**Opcode**) and on what data/addresses (**Operands**).
  * **20-Bit Example (`Multiply 49 × 207`, Opcode `0101`):**
    * Opcode = `0101` (4 bits)
    * Operand 1 (`49` in 8-bit binary) = `00110001`
    * Operand 2 (`207` in 8-bit binary) = `11001111`
    * **Encoded 20-bit Instruction:** `0101 00110001 11001111`.

---

### 50. Trace Code Output & Write a `while` Loop Program
* **Frequency:** 2 / 7 Papers | **Marks:** 3–6M  
* **Textbook Ref:** Block 2, Unit 3 (Sec 3.4.2)  
* **Past Appearances:** Dec 25 Q1(f), Jun 26 Q1(f)  
* **Mnemonic:** **`I`nitialize → `while (Condition)` → `U`pdate `C`ounter**  
* **Exam Answer:**
  * **Even Numbers `2` to `100` Using `while` Loop:**
    ```c
    int i = 2;
    while (i <= 100) {
        printf("%d ", i);
        i = i + 2;
    }
    ```
  * **Tracing Tip:** Always track variable values step-by-step in a small table (`i`, `condition`, `output`) so you never miss off-by-one boundary values.