# HackMan — Intelligent Hangman Agent

Department of Computer Science Engineering
UE23CS352A: Machine Learning Hackathon

This repository contains an implementation and experimental pipeline for building an intelligent Hangman assistant that combines a Hidden Markov Model (HMM) oracle with a Reinforcement Learning (RL) decision agent.

The goal: solve Hangman puzzles from a fixed 50,000-word corpus efficiently — maximizing wins while minimizing wrong and repeated guesses.

## Repository structure

- `HackMan_Code.ipynb` — Main notebook containing HMM construction, RL environment and agent implementation, training loops, and evaluation.
- `corpus.txt` — the 50,000-word training corpus used for the HMM and RL episodes. Place it in the repo root.
- `test.txt` - the test dataset

