---
title: "Master's Thesis"
excerpt: "On Optimal Finite-length Vector Linear Codes in a Broadcast Packet Erasure Channel with Feedback<br/><img src='/images/500x300.png'>"
collection: portfolio
---

## System Structure
<img src="/images/tera_ss.png" alt="System Structure" width="600"/>

On Optimal: Find the coding strategy that reaches the converse

Finite-length: length T < 14

Vector: N (>=2) coding operations per time slot

Linear Codes: Network coding

Broadcast Packet: Send packets to two users simultaneously

Erasure Channel: packets either arrive intact or are erased

Feedback: transmitter knows the channel state at the end of every time slot

## Converse and Achievability
<img src="/images/ms_tree.png" alt="MDP tree to INC tree" width="600"/>

Define a Markov Decision Process (MDP) problem, aiming for maximum success probability.
Apply dynamic programming to solve the MDP problem backward.
The result would be a optimal MDP policy tree with a converse bound of success probability.

Based on the previous MDP policy tree, construct Network Coding tree that reaches the same maximum success probability.

## Achievability
<img src="/images/tera_qam.png" alt="QAM to BER" width="600"/>

Based on the previous MDP policy, construct Network Coding tree that reaches the same maximum success probability.
