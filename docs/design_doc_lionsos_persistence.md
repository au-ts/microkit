## Context
In order to bring persistence in the form of checkpoint/restart to LionsOs, some modifications need to be made to microkit.

Checkpoint/restart on LionsOs requires the Parent PD to:
- RW access child's writable memory (writable ELF, stack & IPC buffer)
- start & stop a child PD
- read and write a threads registers 

## Problem
- current microkit does not provide a way for a parent to read and write it's child's memory (unless its an MR mapped to both)
- there is no microkit wrapper (currently) that calls `seL4_TCB_ReadRegisters` and `write` too

## Solution
- the diff from this branch... (hopefully)