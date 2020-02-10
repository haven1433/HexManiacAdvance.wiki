# From Scratch: Move Expansion
This document explains in detail how Move Expansion works in HexManiacAdvance. It attempts to explain all the important details of the original implementation, and then explain what changes are made.

# Prerequisits

This section talks about the parts of the game associated with the original implementation, to provide proper context so that the changes make sense.

## Move Limiter
There are several places in each ROM that refer to the number of moves, generally one thing if this is a valid move and another thing if it’s not. Such code can be found by searching for the three thumb instructions 
```
mov   r0, #177
lsl   r0, r0, #1
cmp   r1, r0
```
which is the 6 hex bytes `B1 20 40 00 81 42`.
FireRed locations: 0D75FC, 0D7E96, 0D7EAE
Emerald locations: 0D8F0C, 0DE83A, 14E504, 14EF4A, 14EF62
(other roms’ locations can be found in src\HexManiac.Core\ViewModels\QuickEditItems\MakeMovesExpandable.cs)
The next instruction is always either a `bls` instruction or a `bhi` instruction, depending on how the code branching works.


## The PP Pointer
Not only are their pointers to the movedata table, but there are also pointers to the PP field within the table. Each game has 5 such pointers. Since the code is looking for the PP of a given move, the code just before the pointer is going to do a multiply by 12, which is the width of the movedata table. The code in all the games looks like this:
```
lsl   r2, r0, #1  @ set r2 =  r0*2
add   r2, r2, r0  @ set r2 += r0 (r2 is now 3*r0)
lsl   r2, r2, #2  @ set r2 *= 4  (r2 is now 12*r0)
```
Note that these three commands appear more places than just the 5 uses of the PP field pointer. But each PP field pointer has these three instructions shortly before it.

# Changes

## Edit code to remove the move limiter
After finding matches to `B1 20 40 00 81 42` to find where the limiter applies, we can change all the `lsl` commands to `lsl   r0, r0, #9`, making only a single-byte change per location. So the limiter is now 90,624 moves instead of 354.

## Update PP Pointer to be standard movedata pointer
HexManiacAdvance can auto-repoint, but only for tables that it recognizes. So whenever the movedata table gets expanded, we want all the PP pointers to update as well. We can get this behavior by just changing all the pointers to point directly to the movedata table.

## Update PP pointer uses to expect movedata pointer instead
Since we can do a multiply-by-12 in just 2 instructions instead of 3, that leaves a third instruction that we can use to add 4 to the pointer, making it work correctly even though it's pointing at the table instead of the PP field. So the 3 new instructions are:
```
mov   r2, #12
mul   r2, r0
add   r2, r2, #4
```