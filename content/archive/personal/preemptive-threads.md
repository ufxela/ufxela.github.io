---
title: "A Funny Bug"
date: 2020-03-03
draft: false
description: "When working on preemptive threads for an armv6 chip, I came across a funny bug"
---

*Originally published 2020-03-03 on personal.ufxela.com.*

*[Cover photo omitted in archive restore: recursive_eye.png — binary asset not yet migrated]*

### Background
So I'm writing a preemptive thread library to run on an armv6 chip (specifically, the chip on the Raspberry Pi A+, running bare metal). Without going into too much detail, here's a rough overview of how I preempt threads: I've set up a timer interrupt, where the corresponding interrupt handler chooses the next thread to run and then context switches to that thread. When the interrupt handler is called, it pushes registers of the interrupted thread (i.e. the context we're switching from) into the stack, and at the end of the interrupt handler, when returning to regular execution, these registers are popped from the stack. Thus, in order to have the interrupt handler exit into the new context, we do some "brain surgery" onto the stack by loading and storing to the locations of these registers in the stack in order to (1) save the context we're switching from, and (2) to inject in the context we're switching to (so that once the registers are popped from the stack, the values of those registers correspond to the context we're trying to switch to). The way I chose to do this was to load and store to constant value offsets to the stack (e.g. `str r, [sp, #16]). I calculated these offsets from a variety of print statements. 

### Crazy Symptoms
I should also note that inside the interrupt handler, I added a print statement for debugging purposes. I also created some local variables earlier in the interrupt handler, also for debugging purposes, which I printed out in the print statement. Here's where things get weird. The preemptive thread library worked on the basic test I was running it on. However, when I took out this debugging print statement, everything fell apart--when exiting the interrupt handler, I was branching to some bogus PC value (that wasn't even a multiple of 4). Furthermore, and this is really messed up, even if I didn't delete the print, if I were instead to change the it in certain ways, everything would still burn to the ground. For example, if I deleted the last variadic argument, which was a local variable which I'd saved earlier, storing the CPU timer's cycle count, then kapoof. And also, if I deleted this cycle count variable, and just hard coded a 5 in it's place in the print statement, things died. It was baffling. Hysterical.  

And let's take a step back. These threads were working with some arbitrary print statement that I added. Moreover, there was something so specific about this print statement that if I even removed one of it's arguments, then everything would fall apart. What the heck? I had two concerns: (1) why??? (perhaps 3 question marks is not enough) and (2) how had I "magically" stumbled upon the perfect print statement that make everything work? Nothing made sense. 

### The solution
Late at night, while trying to sleep, I stumbled upon the solution. It was the stack. That stupid stack. Or I guess more accurately that stupid coder. Because I created extra local variables in my interrupt handler, I'm assuming that the compiler realized it would be best to push some callee saved registers onto the stack to free up more register room. Which meant that when I deleted local variables, the stack shifted and my hard coded offsets became nonsense. Furthermore, if I removed the print statement, then since that print statement was the only place where some local variables like cycle count were used, I think the compiler just decided to optimize these local variables out, thus shifting the stack still. So it wasn't really by magical chance that I'd stumbled upon the perfect print statement to make context switching work, I was just being a bad coder. Ugh. To make everything run without the print statement, I had to change my offsets. Crazy bug; stupid solution, if you can even consider it a solution.

Now I'm left wondering--is there a better way to encode the offsets? After talking to people, it seems not, but let me know if you have ideas!
