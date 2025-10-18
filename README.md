🧩 Bridge Crossing Puzzle — Expert System Solver

This project implements an AI-based expert system to solve the classic “Bridge and Torch” puzzle using Python and the Experta rule-based reasoning framework.

🎯 Problem

Four people need to cross a bridge at night with only one torch:

You (1 minute)

Assistant (2 minutes)

Worker (5 minutes)

Scientist (10 minutes)

Only two people can cross at a time, and they must carry the torch.

The challenge: Get everyone across within 17 minutes or less.

🤖 Solution

The notebook models the puzzle as a state-space search problem.

Using experta, it defines logical rules for valid crossings and systematically explores all possible states until it finds the optimal path that satisfies the time constraint.

🧠 Key Features

Built with Experta, a Python library for expert systems

Uses facts and rules to infer valid moves

Tracks visited states to prevent infinite loops

Outputs all possible crossing sequences and total times

Demonstrates AI reasoning and logic-based problem-solving

🧰 Technologies

Python

Experta (rule-based AI)

itertools (combinations & chaining)
