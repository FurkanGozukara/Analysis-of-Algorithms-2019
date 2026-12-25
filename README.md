<!-- SECOURSES:START -->
<div align="center">

# Analysis of Algorithms Course 2019: Slides and C# Sorting Code

**CSE214 at Toros University, spring 2019: slides from asymptotic notation to NP-completeness, C# sorting algorithms, four timing projects and an example final exam.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

CSE214 Analysis of Algorithms teaches how to judge an algorithm before running it, and then how to check that judgement with a stopwatch. This repository has the slides, C# programs and projects Dr. Furkan Gözükara used at Toros University in spring 2019.

The course was not recorded. The slides are complete enough for self-study, and the videos further down help with the C# side and show a real pathfinding problem solved step by step.

## What you get

- 12 slide decks, each as PDF and PowerPoint
- C# code for insertion, merge, quick, heap, bucket and counting sort
- Three quicksort versions that differ only in how they pick the pivot
- Longest common subsequence with recursion and with dynamic programming
- Four projects that compare running times on 100,000 random numbers and schedule 100 jobs
- An example final exam that shows the question types

## 🗂️ Lecture slides

| Deck | Subject | Slides |
|---|---|---|
| 01 | What an algorithm is, correctness and running time | [PDF](Lecture%20Slides/01-Intro.pdf) · [PPTX](Lecture%20Slides/01-Intro.pptx) |
| 02 | Growth rates and asymptotic notation | [PDF](Lecture%20Slides/02-AsymptoticNotation.pdf) · [PPTX](Lecture%20Slides/02-AsymptoticNotation.pptx) |
| 03 | Recurrences and the Master Method | [PDF](Lecture%20Slides/03-SolvingRecurrences.pdf) · [PPTX](Lecture%20Slides/03-SolvingRecurrences.pptx) |
| 04 | Divide and conquer | [PDF](Lecture%20Slides/04-DivideAndConquerDesignParadigm.pdf) · [PPTX](Lecture%20Slides/04-DivideAndConquerDesignParadigm.pptx) |
| 05 | Quicksort and pivot choice | [PDF](Lecture%20Slides/05-Quicksort.pdf) · [PPTX](Lecture%20Slides/05-Quicksort.pptx) |
| 06 | Linear time sorting | [PDF](Lecture%20Slides/06-Linearsorting.pdf) · [PPTX](Lecture%20Slides/06-Linearsorting.pptx) |
| 06 | Radix sort | [PDF](Lecture%20Slides/06-Linearsorting_RadixSort.pdf) · [PPTX](Lecture%20Slides/06-Linearsorting_RadixSort.pptx) |
| 07 | Heaps and heapsort | [PDF](Lecture%20Slides/07-Heapsort.pdf) · [PPTX](Lecture%20Slides/07-Heapsort.pptx) |
| 08 | Dynamic programming | [PDF](Lecture%20Slides/08-Dynamic_Programming.pdf) · [PPTX](Lecture%20Slides/08-Dynamic_Programming.pptx) |
| 09 | Greedy algorithms and job scheduling | [PDF](Lecture%20Slides/09-GreedyAlgorithms.pdf) · [PPTX](Lecture%20Slides/09-GreedyAlgorithms.pptx) |
| 10 | Graphs, vertices and edges | [PDF](Lecture%20Slides/10-Graphs.pdf) · [PPTX](Lecture%20Slides/10-Graphs.pptx) |
| 11 | P, NP, NP-complete and undecidable problems | [PDF](Lecture%20Slides/11-Complexity_Classes.pdf) · [PPTX](Lecture%20Slides/11-Complexity_Classes.pptx) |

The decks are adapted from lecture notes of other universities. The first page of each one names its source.

## 💻 C# source code

| Algorithm | Folder |
|---|---|
| Insertion sort | [insertion sort](source%20codes/insertion%20sort) |
| Merge sort | [merge sort](source%20codes/merge%20sort) |
| Counting the steps of O(n²) and O(2ⁿ) loops | [week 3](source%20codes/week%203) |
| Quicksort, three pivot strategies | [week 5 quick sort](source%20codes/week%205%20quick%20sort) |
| Bucket sort | [week 6 bucket sort](source%20codes/week%206%20bucket%20sort) |
| Counting sort with a radix sort helper | [week 6 counting sort](source%20codes/week%206%20counting%20sort) |
| Heapsort | [week 7 heap sort](source%20codes/week%207%20heap%20sort) |
| Running deep recursion with a bigger stack | [week 7 increase csharp stack size](source%20codes/week%207%20increase%20csharp%20stack%20size) |
| Longest common subsequence | [week 8 LCS Dynamic Programming](source%20codes/week%208%20LCS%20Dynamic%20Programming) |
| City distances as linked list entries | [week 13 linked list implentation](source%20codes/week%2013%20linked%20list%20implentation) |

## 📝 Projects and exam

- [Project 1](Project%201.pdf): merge sort against insertion sort, five runs each
- [Project 2](Project%202.pdf): adds quicksort on random, sorted and reversed data
- [Project 3](Project%203.pdf): adds heapsort
- [Project 4](Project%204.pdf): give 100 jobs to 4 processors with a greedy method, then beat it with another one
- [Final exam example](Final%20Exam%20Example.pdf)
- [Recommended computer science video series](everyone%20watch%20this%20video%20serioes.txt)

## 📺 Videos that help with this course

The first video uses C# to precompute the shortest walking path for every tile of a game map. The other two teach the arrays and loops behind the sorting code.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><img src="https://img.youtube.com/vi/jRTA0iLjv6M/maxresdefault.jpg" width="100%" alt="Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#"></a><br><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><b>Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#</b></a><br><a href="https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=3ZLcBTrijLM"><img src="https://img.youtube.com/vi/3ZLcBTrijLM/maxresdefault.jpg" width="100%" alt="C# Programming For Beginners - Lecture 4: Multi-Dimensional Arrays, String Join, Sorting, Iterations"></a><br><a href="https://www.youtube.com/watch?v=3ZLcBTrijLM"><b>C# Programming For Beginners - Lecture 4: Multi-Dimensional Arrays, String Join, Sorting, Iterations</b></a><br><a href="https://furkangozukara.com/videos/c-programming-for-beginners-lecture-4-multi-dimensional-arrays-string/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=Zporv6CfrLs"><img src="https://img.youtube.com/vi/Zporv6CfrLs/maxresdefault.jpg" width="100%" alt="C# Programming For Beginners - Lecture 6: WPF, For, Foreach, Do, While Loops, Message Box, Try Parse"></a><br><a href="https://www.youtube.com/watch?v=Zporv6CfrLs"><b>C# Programming For Beginners - Lecture 6: WPF, For, Foreach, Do, While Loops, Message Box, Try Parse</b></a><br><a href="https://furkangozukara.com/videos/c-programming-for-beginners-lecture-6-wpf-for-foreach-do-while-loops/">Chapters, notes and transcript</a></td>
</tr>
</table>

The [2018 edition](https://github.com/FurkanGozukara/CSE214_2018) has more examples, among them binary search and matrix chain multiplication. University e-mail: furkan.gozukara@toros.edu.tr

## 📖 Guides on furkangozukara.com

- [C# Tutorial: Full Course For Beginners 👨‍💻 (FREE) - In English 2022](https://furkangozukara.com/playlists/c-tutorial-full-course-for-beginners-free-in-english-2022/): Programming is the process of creating computer programs that allow users to interact with a computer system to perform specific tasks.
- [C# Programming (Advanced/Intermediate) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-advanced-intermediate-full-course-free/): A Comprehensive Guide to .NET Programming, Database Design.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!
- [Software Engineering Full Course: Requirements, Design, Testing & Delivery (14 Lectures)](https://furkangozukara.com/playlists/software-engineering-full-course-requirements-design-testing-delivery/): Learn software engineering with this free 14-lecture full course: requirements, UML-style modeling, software architecture, Git and code review, testing.

## ❓ Questions and answers

**Where can I find quicksort in C#?**

In [week 5 quick sort](source%20codes/week%205%20quick%20sort). It has three versions, including one that takes the median of three elements as the pivot.

**Why does recursive quicksort crash with a stack overflow in C#?**

A bad pivot on sorted data makes the recursion very deep. [This example](source%20codes/week%207%20increase%20csharp%20stack%20size) runs the sort in a thread with a larger stack.

**Do I have to use C# for the projects?**

No. The project files allow any programming language and platform.

**Are there lecture videos for Analysis of Algorithms?**

This course has no recordings. The [C# beginner course](https://furkangozukara.com/playlists/c-tutorial-full-course-for-beginners-free-in-english-2022/) covers the arrays, lists and loops that the code needs.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
