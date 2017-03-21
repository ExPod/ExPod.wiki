In distributed systems, *transparency* "is the concealment from the user of the separation of components of a distributed system so that the system is perceived as a whole". 

https://www.pearsonhighered.com/program/Coulouris-Distributed-Systems-Concepts-and-Design-5th-Edition/PGM85317.html

or 

http://distributed.cs.luc.edu (George's unmaintained course notes)

- *Access Transparency* - enables local and remote objects to be accessed using identical operations (e g., read file..) Ideally, the client doesn't even know that you're in a place without access to your SSOT in the cloud

- *Location transparency* - location of resources is hidden. That is, ExPod would essentially be able to impersonate resources that are otherwise unavailable (e.g. your cloud photos) and make them look available to your phone and other mobile clients (including your laptop)

- *Migration transparency* - resources can move without changing names, a.k.a. swizzling.

- *Replication Transparency* - users cannot tell how many copies exist

- *Concurrency Transparency* - multiple users can hare resources automatically

- *Parallelism Transparency* - activities can happen in parallel without user knowing about it

- *Failure Transparency* - concealment of faults