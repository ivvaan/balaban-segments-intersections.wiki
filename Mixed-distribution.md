This is a mixture of Long (1/3 of segments) and Short (2/3 of segments) distributions. The distribution is tailored to show Optimal algorithm's advantages. Starting from several hundred thousands segments it beats all another algorithms. 

Of cause it is highly artificial distribution and Optimal's advantage not so big to recommend its usage in practical applications. Still, it shows "prove of concept".

PS
Stated above was true until the end of December 2023. At that moment, the binary search used in FindIntI was modified based on this video: https://www.youtube.com/watch?v=1RIPMQQRBWk and is now substantially faster (at least, for the line segments). The binary search was exactly where the Fast algorithm was defeated by the Optimal algorithm. So, now Fast algorithm is the winner in this distribution too. For the line segments, it needs billions of segments, at least, for Optimal to have a chance to win.