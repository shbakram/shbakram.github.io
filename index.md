---
layout: vics
title: Shoaib Akram
---

I am a **Senior Lecturer** (*US equivalent: Associate Professor*) in the School of Computing at the **Australian National University (ANU)** in Canberra, where I have been since *2020*{: .y}. I received my **PhD** (*2019*{: .y}) in Computer Science and Engineering from **Ghent University** (Belgium) under the supervision of [Lieven Eeckhout](https://users.elis.ugent.be/~leeckhou/), and hold an **M.S.** (*2009*{: .y}) in Electrical and Computer Engineering from the **University of Illinois Urbana-Champaign** (USA).
{: .bio}

I received the **Fulbright Scholarship** from the U.S. government (*2007–2009*{: .y}, [University of Illinois](https://illinois.edu/)) and a **Marie Curie Fellowship** from the EU Commission (*2010–2012*{: .y}, [FORTH-ICS](https://www.ics.forth.gr/), Crete).
{: .bio}

I am interested in **computer systems** in general and **memory and storage systems** in particular. My research approach intersects the boundary between the **hardware, OS, and language runtime**.
{: .bio}

I lead the [**V**ertically **I**ntegrated **C**omputer **S**ystems (**VICS**)](#students) research group. **Looking for an Honours or PhD project?** [See current openings](#join).
{: .bio}

I regularly serve on the program committees of the leading computer architecture and systems conferences, including MICRO, HPCA, ISCA and ASPLOS.

{: .bio}

Profile & Resources
{: .res-t}

- [Long Bio](assets/papers/bio_long.pdf)
- [Short Bio](assets/papers/bio_short.pdf)
- [My ANU School of Computing Page](https://comp.anu.edu.au/people/shoaib-akram/)
- [Curriculum vitae](cv/CV.pdf)
- [Google Scholar](https://scholar.google.com/citations?user=vwB9Q54AAAAJ&hl=en)
- [PhD Dissertation](assets/papers/phd-thesis.pdf)
- [Teaching Slides](slides/)
{: .links}

## News {#news}

- <img class="news-cover" src="assets/quac-book-cover.jpg" alt="Cover of the book CPU Design with QuAC: a duck drawn from logic gates above the title" width="900" height="1274" loading="lazy"> I am working on a book writing project during the 2026 Xmas holidays. (Note to self: Write more papers if you want promotion to Level D!) Along with others, I will be releasing a book on CPU design using the QuAC Instruction Set. It also includes our reflections from many years of teaching computer architecture. 
- My COMP2300 **CPU Design Assignment** won a <span class="award-text">2026 CSS Nifty Assessment Award</span>. Students nominate the assessments, and the college's student experience panel recognises those they find engaging, innovative and impactful. Thank you to everyone who nominated it! And thanks to the brilliant tutors over the years who helped design and revise it. Thank you, Belinda Bergin, Student Experience Specialist and Manager, Convener Alliance, in the ANU College of Systems and Society for the news!
- I will be teaching an [advanced computer architecture](https://programsandcourses.anu.edu.au/course/comp4045) course in Semester 1, 2027. Please check the tentative [outline](assets/papers/outline4045.pdf). It will feature a mix of classical and emerging topics on the subject. 
- Rehan Qasim (AI Compiler Engineer @ 10xEngineers) will join VICS as a PhD student in January 2027. He is a gold medalist at UET Lahore. Welcome Rehan!
- Hard work pays off! Iacovos Kolokasis (ASPLOS'23, PLDI'26) is now a Senior Software Engineer at Oracle working alongside the OpenJDK Garbage Collection team, with a focus on G1 GC!  
- I am serving on the program committee for [International Symposium on High-Performance Parallel and Distributed Computing (HPDC)](https://hpdc.sci.utah.edu/2027/), 2027.
- I am serving on the program committee for [International Symposium on Computer Architecture (ISCA)](https://iscaconf.org/isca2027/), 2027.
- I gave a [talk](assets/slides/flexheap_pldi26.pdf) on heap resizing at [SAPLING 2026](https://comp.anu.edu.au/sapling/2026/index.html) held at ANU. 
- We have a [PLDI 2026 paper](https://dl.acm.org/doi/10.1145/3808247) on heap resizing for I/O-intensive applications running on top of the JVM.
- I am the poster co-chair for [ASPLOS 2027](https://www.asplos-conference.org/asplos2027/committee/#organizing-committee).
{: .news}

## Research {#research}

### Current research

My research focuses on evaluating and optimising the emerging memory and storage hierarchy, with a particular emphasis on memory capacity expansion for native and managed-runtime workloads. Many of my projects take a cooperative hardware/software approach. My broader interests include computer architecture and performance analysis and evaluation.

### Research highlights

<div class="table-scroll">
<table class="highlights">
  <thead><tr><th scope="col">Venue</th><th scope="col">Paper</th><th scope="col">Highlight</th></tr></thead>
  <tbody>
    <tr><td>PLDI 2026</td><td><a href="assets/papers/pldi26-final.pdf">FlexHeap: Dynamic I/O-Aware Heap Resizing for Managed Applications</a></td><td>Resizes the JVM heap at run time, trading memory between the heap and the I/O cache for data-intensive applications.</td></tr>
    <tr><td>ASPLOS 2023</td><td><a href="assets/papers/asplos23-teraheap.pdf">TeraHeap: Reducing Memory Pressure in Managed Big Data Frameworks</a></td><td>Extends the managed heap onto fast storage to relieve DRAM pressure in frameworks such as Spark.</td></tr>
    <tr><td>TACO 2025</td><td><a href="assets/papers/tacoSPIRITfinal2024.pdf">SPIRIT: Scalable and Persistent In-Memory Indices for Real-Time Search</a></td><td>Builds scalable, persistent in-memory indices for real-time search.</td></tr>
    <tr><td>TACO 2021</td><td><a href="assets/papers/taco-2021-optane.pdf">Performance Evaluation of Intel Optane Memory for Managed Workloads</a></td><td>Evaluates Intel Optane persistent memory as main memory for managed workloads.</td></tr>
    <tr><td>SIGMETRICS 2019</td><td><a href="assets/papers/pomacs09-akramA.pdf">Crystal Gazer: A Profile-Driven Garbage Collector to Manage Hybrid Memories</a></td><td>Uses profile-guided object placement to reduce writes to non-volatile memory.</td></tr>
    <tr><td>PLDI 2018</td><td><a href="assets/papers/pldi-final.pdf">Write-Rationing Garbage Collection for Hybrid Memories</a></td><td>Exploits the garbage collector to reduce writes to non-volatile memory.</td></tr>
    <tr><td>PACT 2013</td><td><a href="assets/papers/pact13-fairness.pdf">Fairness-aware Scheduling on Single-ISA Heterogeneous Multicores</a></td><td>Improves fairness and performance on heterogeneous multicore processors.</td></tr>
  </tbody>
</table>
</div>

### Research infrastructure

<div class="infra" markdown="1">
Thanks to generous support from ANU start-up funding, I have built an in-house research infrastructure for evaluating emerging non-volatile memories. It includes terabytes of Intel Optane persistent memory and state-of-the-art solid-state drives.

<a class="btn" href="assets/slides/infrastructure-guide.pdf">Infrastructure guide <span aria-hidden="true">→</span></a>
</div>

## Join VICS {#join}

<div class="join" markdown="1">
<div markdown="1">
### Honours projects

**Build the systems that make computers fast.** Every application depends on how data moves between CPU caches, memory and storage. My Honours students work on exactly that. They build working prototypes, either from scratch or by changing production software such as Lucene and the Java Virtual Machine, and test them on real hardware in our [in-house lab](assets/slides/infrastructure-guide.pdf).

**Recent projects**

- ZTera: extending Java heaps using compressed memory
- APCache: an adaptive cache in heterogeneous memory for search indices
- Low-overhead speculative taint tracking
- Or bring your own idea in memory and storage systems

**What you'll gain**

- Hands-on experience with operating systems, language runtimes and modern memory and storage hardware
- A substantial research project to show employers or PhD committees. Three VICS students have received the ANU University Medal. [Browse past projects and reports](#alumni).

**Is it a good fit?** You're a strong fit if you did well in [COMP1110](https://programsandcourses.anu.edu.au/course/comp1110) and [COMP2300](https://programsandcourses.anu.edu.au/course/comp2300) (or [ENGN2219](https://programsandcourses.anu.edu.au/course/engn2219) from 2022 onward), have a good grasp of algorithms, and program confidently in one of C, C++, Java, Python or Rust. Curiosity about how computers work under the hood matters more than previous research experience.

<a class="btn" href="mailto:shoaib.akram@anu.edu.au?subject=Honours%20project%20enquiry">Email me about Honours <span aria-hidden="true">→</span></a>

Please include your transcript, a few lines on what interests you, and a link to some code you're proud of.
</div>
<div markdown="1">
### PhD openings

**Work on real systems and publish at top venues.** VICS has openings for PhD students. Our research needs strong system-building skills: our students regularly customise industrial-strength software such as Apache Spark, Lucene, OpenJDK and the Linux kernel, and publish their work at venues such as ASPLOS and PLDI.

**Where it leads**

- Iacovos Kolokasis (ASPLOS'23, PLDI'26) was a Meta PhD Fellow and is now a Senior Software Engineer at Oracle, working with the OpenJDK garbage collection team.
- [Meet our current PhD students](#students).

**Is it a good fit?** You enjoy building and measuring real systems and you have strong programming skills. I am especially keen to hear from students with a background in computer architecture.

<a class="btn" href="mailto:shoaib.akram@anu.edu.au?subject=PhD%20enquiry">Email me about a PhD <span aria-hidden="true">→</span></a>

Please include your CV, your transcripts and a short note on the research problems that interest you.
</div>
</div>

## PhD Students {#students}

- **Jackson Kilrain-Mottram**\
  *PhD student, 2024 –*\
  Thesis Topic: Effective Operation Scheduling for Distributed Storage Systems
- **[Iacovos Kolokasis](https://www.csd.uoc.gr/~kolokasis/)**\
  *PhD co-advisor with [Angelos Bilas](http://users.ics.forth.gr/~bilas/), University of Crete, 2020 – 2027*\
  Thesis Topic: Efficient Storage-Aware Heap Management for the Java Virtual Machine\
  `Data+AI Summit 2021` [Presentation](https://www.youtube.com/watch?v=O1PzEmUJ-X0&ab_channel=Databricks) · [PDF slides](assets/slides/kolokasis_spark_summit_final.pdf)\
  `PhD Workshop at Microsoft Research Cambridge` [Poster](assets/microsoft-poster.pdf)\
  `Meta PhD Fellow, 2022` [Bio](https://research.facebook.com/fellows/kolokasis-iacovos-g/)\
  `ASPLOS 2023` [YouTube Talk](https://www.youtube.com/watch?v=2fSqvkNk07M)\
  `PLDI 2026` [YouTube Talk](https://www.youtube.com/watch?v=GX6PElcL3Do&t=313s)
- **Rehan Qasim**\
  *PhD student, 2027 –*\
  Research Topic: Compiler Optimizations for ML
{: .people}

## VICS Alumni {#alumni}

- **Harold Gao**\
  *Project Student, Bachelor of Advanced Computing, 2026*\
  Research Topic: Low-Overhead Speculative Taint Tracking\
  [PDF version of report](assets/papers/report-gao.pdf)
- **Jingu Lu**\
  *MS Student, Advanced Computing Research Project, 2026*\
  Research Topic: MLP Stacks and Prefetch Control for Multicore Systems\
  [PDF version of report](assets/papers/report-jingyu.pdf)
- **Adnan Hasnat**\
  *Honours Thesis Advisor, Bachelor of Advanced Computing · Graduation: Second semester, 2025*\
  Research Topic: ZTera: Extending Java Heaps Using Compressed Memory\
  `University Medal for Academic Excellence`\
  First Job: Graduate Vulnerability Researcher, InfoSect\
  [PDF version of thesis](assets/papers/honors-thesis-adnan.pdf)
- **Libby Boas**\
  *Project Student, Bachelor of Philosophy (Honours) - Science, 2026*\
  Research Topic: Verifying MLP Stacks\
  [PDF version of report](assets/papers/report-boas.pdf)
- **Kshama Patel**\
  *Honours Thesis Advisor, Bachelor of Advanced Computing · Graduation: Second semester, 2025*\
  Research Topic: ARITHMETY: Adaptive Real-Time Text Inversion over Hybrid DRAM and Persistent Memory\
  First Job: Software Engineer at Atlassian\
  [PDF version of thesis](assets/papers/honors-thesis-kshama.pdf)
- **Yuki Misumi**\
  *MS Student, Project, 2024*\
  Research Topic: Performance Analysis of Java File I/O Methods\
  [PDF version of report](assets/papers/report-misumi.pdf)
- **Itay Yarom**\
  Research Topic: Optimizing Unsorted KV Stores for Small Items\
  *Bachelor of Advanced Computing, Project, 2024*\
  [PDF version of report](assets/papers/report-yarom.pdf)
- **Anson Thai**\
  *Honours Thesis Advisor, Bachelor of Advanced Computing · Graduation: First semester, 2024*\
  Research Topic: APCache: An Adaptive Postings Cache in Heterogeneous Memory for Storage-Resident Search Indices\
  `University Medal for Academic Excellence`\
  First Job: Amazon, Sydney\
  [PDF version of thesis](assets/papers/honors-thesis-anson.pdf)
- **Peter Oslington**\
  *Project Student, Bachelor of Philosophy (Honours) - Science, 2023*\
  Research Topic: Hash Table Optimization\
  [PDF version of report](assets/papers/report-oslington.pdf)
- **Rosalita Rosenberg**\
  *Project Student, Bachelor of Philosophy (Honours) - Science, 2023*\
  Research Topic: Microarchitectural Characterization of Lucene\
  [PDF version of report](assets/papers/report-rosie.pdf)
- **Zack Noyes**\
  *Project Student, Bachelor of Philosophy (Honours) - Science, 2023*\
  Research Topic: Optimizing Off-Heap Java Memory for Lucene\
  [PDF version of report](assets/papers/report-noyes.pdf)
- **Chethin Weerakkody**\
  *Project Student, FDD Eng. & Adv. Comp., 2023*\
  Research Topic: High-Performance Caching for Real-Time Search\
  [PDF version of report](assets/papers/report-weerakkody.pdf)
- **Junming Zhao**\
  *Honours Thesis Advisor, FDD Eng. & Adv. Comp. · Graduation: First semester, 2023*\
  Thesis Topic: HyperCache: A High Capacity Cache for Small Objects over Hybrid Memory\
  `University Medal for Academic Excellence`\
  First Job: Trustworthy Systems, UNSW\
  [PDF version of thesis](assets/papers/honors-thesis-junming.pdf)
- **Harris Loi**\
  *Honours Thesis Advisor, Bachelor of Advanced Computing · Graduation: Second semester, 2022*\
  Research Topic: Persistent Memory-Backed Cache Shutdown/Recovery
- **Jackson Kilrain-Mottram**\
  *Honours Thesis Advisor, Bachelor of Software Engineering · Graduation: Second semester, 2022*\
  Research Topic: Efficient DRAM Caching for Real-Time Search\
  First Job: Instaclustr, Canberra\
  [PDF version of thesis](assets/papers/honors-thesis-kilrain.pdf)
- **Cassandra Chun-Crogan**\
  *Research Assistant, Bachelor of Science, Nov 2021 - May 2022*\
  Research Topic: Graceful Shutdown/Recovery for Persistent Memory-Backed Caching\
  First Job: Software Engineer, Google Sydney
- **Aditya Chilukuri**\
  *Honours Thesis, FDD Eng. & Adv. Comp. · Graduation: First semester, 2022*\
  Thesis Topic: Fast and Scalable Text Search using Non-Volatile Main Memory\
  First Job: Software Developer, Australian Government\
  [PDF version of thesis](assets/papers/honors-thesis-adi.pdf)
- **Angus Atkinson**\
  *Project Student, Bachelor of Advanced Computing, 2022*\
  Research Topic: Scalable Real-Time Search over Hybrid Memories
- **Anson Thai**\
  *Project Student, Bachelor of Advanced Computing, 2021, 2022*\
  Research Topic: Optimizing Hash Table-Based Inverted Indices for Persistent Memory\
  [PDF version of (most) recent project report](assets/papers/comp3770-2022-S1-VSB.pdf)
{: .people}

## Teaching {#teaching}

I teach courses related to computer systems, (micro)architecture, and systems programming. I designed a number of courses from scratch. The computer microarchitecture course is an advanced (graduate level) course. COMP2310 is ANU's systems programming course. COMP2300 and ENGN2219 are our introductory computer systems courses. 

Lecture slides for COMP2300/ENGN2219 and COMP3710 are available on the [Teaching Slides](slides/) page. 

- **Semester 1, 2027** · [Parallel Computer Architecture (COMP4045)](https://programsandcourses.anu.edu.au/course/comp4045)
- **Semester 1, 2023–2026** · [Computer Architecture (COMP2300/ENGN2219)](https://cs.anu.edu.au/courses/comp2300/)
- **Semester 1, 2021, 2022** · [Computer Systems and Organization (ENGN2219)](https://cs.anu.edu.au/courses/engn2219/)
- **Semester 2, 2021, 2022** · [Computer Microarchitecture (COMP3710)](https://cs.anu.edu.au/courses/comp3710-uarch/)
- **Semester 2, 2022, 2023** · [Systems, Networks, and Concurrency (COMP2310)](https://comp.anu.edu.au/courses/comp2310/)
- **Semester 2, 2026** · [Operating Systems Implementation (COMP3300)](https://comp.anu.edu.au/courses/comp3300/), with [Alwen Tiu](https://comp.anu.edu.au/people/alwen-tiu/)
{: .ser}

### Guest Lectures at ANU

- **Hardware Speculation: The Key to High Performance in Modern Processors**\
  *COMP3710, Compilers (Semester 1, 2023)* · [PDF slides](assets/slides/speculation.pdf)
- **A Dive into Computer Systems Research**\
  *COMP4450, Advanced Computing Research Methods (Semester 1, 2023)* · [PDF slides](assets/slides/systems-research.pdf)
{: .people}

## Service and Professional Activities {#service}

*Recent*
- **ANU** · Assistant - Associate Director (International Partnerships)
- **HiCOMB** · IEEE International Workshop on High Performance Computational Biology\
  Member, Program Committee: 2023
- **ASPLOS** · Architectural Support for Programming Languages and Operating Systems\
  Member, Program Committee: 2023, 2025, 2026\
  Member, External Review Committee: 2020
- **HPCA** · International Symposium on High-Performance Computer Architecture\
  Member, Program Committee: 2023, 2025, 2027\
  Member, External Review Committee: 2021
- **MICRO** · International Symposium on Microarchitecture\
  Member, Program Committee: 2022, 2023, 2025, 2026\
  Member, External Review Committee: 2021, 2024
- **ISPASS** · International Symposium on Performance Analysis of Systems and Software\
  Member, Program Committee: 2022
- **ISCA** · International Symposium on Computer Architecture\
  Member, External Review Committee: 2020, 2021, 2022\
  Member, Program Committee: 2024, 2027
- **ISMM** · International Symposium on Memory Management\
  Member, Program Committee: 2019, 2021, 2022, 2023, 2024
- **OOPSLA** · Object-Oriented Programming, Systems, Languages & Applications\
  Member, External Review Committee: 2020
{: .ser}

## Publications {#publications}

- *PLDI 2026*\
  **FlexHeap: Dynamic I/O-Aware Heap Resizing for Managed Applications**\
  Iacovos G. Kolokasis, Shoaib Akram, Foivos Zakkak, Polyvios Pratikakis, and Angelos Bilas\
  ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI), 2026.\
  [PDF pre-print](assets/papers/pldi26-final.pdf) · [PDF slides](assets/slides/flexheap_pldi26.pdf)
- *MPLR 2025*\
  **SmartSweep: Efficient Space Reclamation in Tiered Managed Heaps**\
  Iacovos G. Kolokasis, Konstantinos Delis, Shoaib Akram, Foivos Zakkak, Polyvios Pratikakis, and Angelos Bilas\
  ACM SIGPLAN International Conference on Managed Programming Languages and Runtimes (MPLR), 2025.\
  [PDF pre-print](assets/papers/mplr-2025-smartsweep.pdf) · [PDF slides](assets/slides/smartsweep_mplr25_kolokasis.pdf)
- *CAL 2025*\
  **Analyzing and Exploiting Memory Hierarchy Parallelism with MLP Stacks**\
  Adnant Hasnat, Wim Heirman, and Shoaib Akram\
  IEEE Computer Architecture Letters, 2025.\
  [PDF pre-print](assets/papers/mlpCAL2025.pdf)
- *TACO 2025*\
  **SPIRIT: Scalable and Persistent In-Memory Indices for Real-Time Search**\
  Adnan Hasnat and Shoaib Akram\
  ACM Transactions on Architecture and Code Optimization (TACO), 2025.\
  [PDF pre-print](assets/papers/tacoSPIRITfinal2024.pdf) · [PDF slides](assets/slides/hipeac-2025-spirit.pdf)
- *TOPLAS 2024*\
  **TeraHeap: Exploiting Flash Storage for Mitigating DRAM Pressure in Managed Big Data Frameworks**\
  Iacovos G. Kolokasis, Giannos Evdorou, Shoaib Akram, Anastasios Papagiannis, Foivos Zakkak, Christos Kozanitis, Polyvios Pratikakis, and Angelos Bilas\
  ACM Transactions on Programming Languages and Systems (TOPLAS), 2024.\
  [PDF pre-print](https://dl.acm.org/doi/10.1145/3700593)
- *SOSP 2023 (Poster)*\
  **DynaHeap: Dynamic Division of DRAM between Heterogeneous Managed Heaps**\
  Iacovos G. Kolokasis, Shoaib Akram, Foivos Zakkak, Polyvios Pratikakis, and Angelos Bilas\
  Symposium on Operating System Principles (SOSP), 2023.\
  [PDF](assets/papers/sosp2023-dynaheap.pdf)
- *ISMM 2023*\
  **Analyzing and Improving the Scalability of In-Memory Indices for Managed Search Engines**\
  Aditya Chilukuri and Shoaib Akram\
  ACM SIGPLAN International Symposium on Memory Management (ISMM), 2023.\
  [PDF](assets/papers/ismm2023-lucene.pdf) · [PDF slides](assets/slides/ismm2023-search-adi.pdf)
- *ASPLOS 2023*\
  **TeraHeap: Reducing Memory Pressure in Managed Big Data Frameworks**\
  Iacovos G. Kolokasis, Giannos Evdorou, Shoaib Akram, Anastasios Papagiannis, Foivos Zakkak, Christos Kozanitis, Polyvios Pratikakis, and Angelos Bilas\
  Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2023.\
  [PDF version of paper](assets/papers/asplos23-teraheap.pdf) · [PDF slides](assets/slides/teraheap-asplos23-kolokasis.pdf)
- *ISPASS 2022*\
  **Scale-Model Architectural Simulation**\
  Wenjie Liu, Wim Heirman, Stijn Eyerman, Shoaib Akram, and Lieven Eeckhout\
  IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2022.\
  [PDF version of paper](assets/papers/ispass-2022-ml-simulation.pdf)
- *CAL 2021*\
  **Scale-Model Simulation**\
  Wenjie Liu, Wim Heirman, Stijn Eyerman, Shoaib Akram, and Lieven Eeckhout\
  IEEE Computer Architecture Letters (CAL), 2021.\
  [PDF version of paper](assets/papers/cal-2021-ssim.pdf)
- *ISMM 2021*\
  **Exploiting Intel Optane Persistent Memory for Full Text Search**\
  Shoaib Akram\
  ACM SIGPLAN International Symposium on Memory Management (ISMM), 2021.\
  [PDF version of paper](assets/papers/ismm-2021-search.pdf) · [PDF slides](assets/slides/ismm-2021-search.pdf)
- *TACO 2021*\
  **Performance Evaluation of Intel Optane Memory for Managed Workloads**\
  Shoaib Akram\
  ACM Transactions on Architecture and Code Optimization (TACO), 2021.\
  [PDF version of paper](assets/papers/taco-2021-optane.pdf)
- *TACO 2021*\
  **Reliability-Aware Garbage Collection for Hybrid DRAM-HBM Memories**\
  Wenjie Liu, Shoaib Akram, and Lieven Eeckhout\
  ACM Transactions on Architecture and Code Optimization (TACO), 2021.\
  [PDF version of paper](assets/papers/taco-riskrelief.pdf)
- *MoreVMs 2019*\
  **To Expose, or Not to Expose, Hardware Heterogeneity to Runtimes!**\
  Shoaib Akram\
  Modern Language Runtimes, Ecosystems, and VMs (MoreVMs), held alongside &lt;programming&gt;, 2019.\
  [PDF version of paper](assets/papers/morevms19.pdf) · [PDF slides](assets/slides/morevms-2019.pdf)
- *NVMW 2019*\
  **Kingsguard: Write-Rationing Garbage Collection for Hybrid Memories**\
  Shoaib Akram, Jennifer Sartor, Kathryn McKinley and Lieven Eeckhout\
  Annual Non-Volatile Memories Workshop (NVMW), 2019.\
  [PDF version of paper](assets/papers/nvmw19.pdf) · [PDF slides](assets/slides/nvm-2019-kingsguard.pdf)
- *ISPASS 2019*\
  **RPPM: Rapid Performance Prediction of Multithreaded Workloads on Multicore Processors**\
  Sander De Pestel, Sam Van den Steen, Shoaib Akram, and Lieven Eeckhout\
  IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2019.\
  [PDF version of paper](assets/papers/ispass2019-sander.pdf) · [PDF slides](assets/slides/ispass-RPPM.pdf)
- *ISPASS 2019*\
  **Emulating and Evaluating Hybrid Memory for Managed Languages on NUMA Hardware**\
  Shoaib Akram, Jennifer Sartor, Kathryn McKinley and Lieven Eeckhout\
  IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2019.\
  [PDF version of paper](assets/papers/ispass2019-pcm.pdf) · [PDF slides](assets/slides/ispass-2019.pdf)
- *SIGMETRICS 2019*\
  **Crystal Gazer: A Profile-Driven Garbage Collector to Manage Hybrid Memories**\
  Shoaib Akram, Jennifer Sartor, Kathryn McKinley and Lieven Eeckhout\
  ACM International Conference on Measurement and Modeling of Computer Systems (SIGMETRICS), 2019.\
  [PDF version of paper](assets/papers/pomacs09-akramA.pdf) · [PDF slides](assets/slides/sigmetrics-final.pdf)
- *CAL 2018*\
  **RPPM: Rapid Performance Prediction of Multithreaded Applications on Multicore Hardware**\
  Sander De Pestel, Sam Van den Steen, Shoaib Akram, and Lieven Eeckhout\
  IEEE Computer Architecture Letters (CAL), 2018.\
  [PDF version of paper](assets/papers/cal2018-RPPM.pdf)
- *PLDI 2018*\
  **Write-Rationing Garbage Collection for Hybrid Memories**\
  Shoaib Akram, Jennifer Sartor, Kathryn McKinley and Lieven Eeckhout\
  ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI), 2018.\
  [PDF version of paper](assets/papers/pldi-final.pdf) · [PDF slides](assets/slides/pldi-slides-2018.pdf)
- *PASS 2018*\
  **Managing Hybrid Memories by Predicting Object Write Intensity**\
  Shoaib Akram, Kathryn McKinley, Jennifer Sartor, and Lieven Eeckhout\
  Programming Across the System Stack (PASS), held alongside &lt;programming&gt;, 2018.\
  [PDF version of paper](assets/papers/pass18.pdf) · [PDF slides](assets/slides/pass18-nice.pdf)
- *TC 2017*\
  **DEP+BURST: Online DVFS Performance Prediction for Energy-Efficient Managed Language Execution**\
  Shoaib Akram, Jennifer Sartor, and Lieven Eeckhout\
  IEEE Transactions on Computers (TC), 2017.\
  [PDF version of paper](assets/papers/TC17-dep.pdf)
- *TACO 2016*\
  **Boosting the Priority of Garbage: Scheduling Collection on Heterogeneous Multicore Processors**\
  Shoaib Akram, Jennifer Sartor, Kenzo Van Craeynest, Wim Heirman, and Lieven Eeckhout\
  ACM Transactions on Architecture and Code Optimization (TACO), 2016.\
  [PDF version of paper](assets/papers/taco16-boosting.pdf) · [PDF slides](assets/slides/hipeac17-boosting.pdf)
- *ISPASS 2016*\
  **DVFS Performance Prediction for Managed Multithreaded Applications**\
  Shoaib Akram, Jennifer Sartor, and Lieven Eeckhout\
  IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2016.\
  [PDF version of paper](assets/papers/ispass16-dep.pdf) · [PDF slides](assets/slides/ispass16-dep.pdf)
- *PACT 2013*\
  **Fairness-aware Scheduling on Single-ISA Heterogeneous Multicores**\
  Kenzo Van Craeynest, Shoaib Akram, Wim Heirman, Aamer Jaleel, and Lieven Eeckhout\
  International Conference on Parallel Architectures and Compilation Techniques (PACT), 2013.\
  [PDF version of paper](assets/papers/pact13-fairness.pdf) · [PDF slides](assets/slides/pact2013-fairness.pdf)
- *MASCOTS 2012*\
  **Understanding Scalability and Performance Requirements of I/O-intensive Applications on Future Multicore Servers**\
  Shoaib Akram, Manolis Marazakis, and Angelos Bilas\
  IEEE International Symposium on Modeling, Analysis and Simulation of Computer and Telecommunication Systems (MASCOTS), 2012.\
  [PDF version of paper](assets/papers/cpio-mascots12.pdf) · [PDF slides](assets/slides/cpio-mascots12.pdf)
- *CAOS 2012*\
  **NUMA Implications for Storage I/O Throughput in Modern Servers**\
  Shoaib Akram, Manolis Marazakis, and Angelos Bilas\
  Computer Architecture and Operating System Co-design (CAOS), held alongside HiPEAC, 2012.\
  [PDF version of paper](assets/papers/akram-caos12.pdf)
- *DEBS 2012*\
  **Understanding and Improving the Cost of Scaling Distributed Event Processing**\
  Shoaib Akram, Manolis Marazakis, and Angelos Bilas\
  ACM International Conference on Distributed Event-Based Systems (DEBS), 2012.\
  [PDF version of paper](assets/papers/cpio-mascots12.pdf) · [PDF slides](assets/slides/debs12-akram.pdf)
- *CAOS 2011*\
  **A Sleep-based Communication Mechanism to Save Processor Utilization in Distributed Streaming Systems**\
  Shoaib Akram and Angelos Bilas\
  Computer Architecture and Operating System Co-design (CAOS), held alongside HiPEAC, 2011.\
  [PDF version of paper](assets/papers/caos11-final.pdf)
- *IJRC 2010*\
  **A Workload-adaptive and Reconfigurable Bus Architecture for Multicore Processors**\
  Shoaib Akram, Alexandros Papakonstantinou, Rakesh Kumar, Deming Chen\
  International Journal of Reconfigurable Computing (IJRC), 2010.
- *SASP 2009*\
  **Workload Adaptive Shared Memory Multicore Processors with Reconfigurable Interconnects**\
  Shoaib Akram, Rakesh Kumar, Deming Chen\
  IEEE Symposium on Application Specific Processors (SASP), 2009.\
  [PDF version of paper](assets/papers/sasp-2009-interconnects.pdf)
- *ASPDAC 2008*\
  **VEBoC: Variation and Error-Aware Design for Billions of Devices on a Chip**\
  Shoaib Akram, Scott Cromar, Gregory Lucas, Alexandros Papakonstantinou, and Deming Chen\
  IEEE/ACM Asia and South Pacific Design Automation Conference (ASPDAC), 2008.\
  [PDF version of paper](assets/papers/akram-aspdac08.pdf)
{: .pubs}

## Beyond the Lab {#elsewhere}

### Social Media

I am active on [LinkedIn](https://www.linkedin.com/in/shoaib-akram-58999211b/).

- [Sam Altman, the Five-Minute Rule, and the Future of AI Memory](https://www.linkedin.com/pulse/sam-altman-five-minute-rule-future-ai-memory-shoaib-akram-533mc/)
- [On Indirection in Computer Science](https://lnkd.in/p/ghAua3uu)
- [On MLP Stacks](https://lnkd.in/p/gKf9euVS)

### Family

I am fortunate to have two amazing sisters who are *real* doctors: [Rakhshanda Akram](https://www.doximity.com/pub/rakhshanda-akram-md) and [Mahreen Akram](https://www.doximity.com/pub/mahreen-akram-md).
