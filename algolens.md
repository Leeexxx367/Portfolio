---
layout: project
type: project
image: img/algolens/algolens-square.png
title: "AlgoLens"
date: 2026
published: true
labels:
  - Python
  - Flet
  - Data Structures
  - Algorithms
summary: "A team project for our DSA class: an interactive visualizer that runs data structures and algorithms one step at a time, with the matching line of code lit up beside it."
---

AlgoLens (Algo_Visualizer) is our final project for Data Structures and Algorithms, built with Python and [Flet](https://flet.dev). It lets you watch an algorithm run one step at a time. Each step is drawn on screen while the matching line of code is highlighted beside it, so you can see what the algorithm does and why. The app has a soft, neomorphic design in maroon and cream, with a dark mode.

## What it does

* Step-by-step playback with Play/Pause, Step, Step back, Reset and a speed slider
* A live code panel with Pseudocode, C, C++, Java and Python views
* Live counters and the time and space complexity of each algorithm
* Your own input, or randomly generated values
* Topics: Arrays, Sorting, Linked Lists, Stacks, Queues, Trees and Graphs
* A Windows installer, so it runs without installing Python

## My role

I was a backend developer on a team of ten, working on the **linear data structures: Linked Lists and Stacks**. Each topic has a `*_logic.py` file that holds the algorithm and produces one step at a time, and a matching page file that draws those steps. My part was the logic that powers the Linked List page (singly, doubly and circular lists: traverse, insert, delete and search) and the Stacks page (Push, Pop, Peek and Clear, built on an array or a linked list).

The project also has automated tests (`python -m unittest`) that check every algorithm against simple reference versions.

## Links

* [Source code on GitHub](https://github.com/P1tch-Black/Algo_Visualizer)

Project adviser: Engr. Godofredo L. Jipus Jr.
