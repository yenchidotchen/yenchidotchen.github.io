---
title: "Master's Thesis"
excerpt: "On Optimal Finite-length Vector Linear Codes in a Broadcast Packet Erasure Channel with Feedback<br/><img src='/images/ms_ss.png' width='600'>"
collection: portfolio
---

## System Structure
<img src="/images/ms_ss.png" alt="System Structure" width="600"/>

On Optimal: Find the coding strategy that reaches the converse

Finite-length: Length T < 14

Vector: N (>=2) coding operations per time slot

Linear Codes: Network coding

Broadcast Packet: Send packets to two users simultaneously

Erasure Channel: Packets either arrive intact or are erased

Feedback: Transmitter knows the channel state at the end of every time slot

## Converse and Achievability
<img src="/images/ms_tree.png" alt="MDP tree to INC tree" width="600"/>

Define a Markov Decision Process (MDP) problem, aiming for maximum success probability.
Apply dynamic programming to solve the MDP problem backward.
The result would be an optimal MDP policy tree with a converse bound on the success probability.

Based on the previous MDP policy tree, construct a Network Coding tree that reaches the same maximum success probability.

## Proofs

Based on the previous MDP policy, construct Network Coding tree that reaches the same maximum success probability.
