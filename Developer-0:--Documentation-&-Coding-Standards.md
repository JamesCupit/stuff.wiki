# Document "Just Enough" 
* Lots of time can wasted writing documents no-one reads. This is often because developers lack awareness of what others need and resort to writing the code out again in a different language - using (eg.) English to describe (eg.) C++.  
* Moreover that documentation often goes out of date and becomes misleading so write as little as possible (but that does not mean none!).

* Code should be as self-documenting as possible, with
** full meaningful names for directories, files, classes, methods and variables without abbreviation. 
** including units of measure when relevant.  For example velocity_in_m_per_sec, compute_length_in_pixels().
** nice formatting
** short files and method lengths that nicely formatted and readable on one page

* Over-commenting is detrimental. Some comments are useful, however, to remind how tricky things are done. Use discretion.

# Document Procedures Not Internal Processes
* developers are adept as working out how code works so documenting internal sequences with diagrams are often a waste of time
* developers are not so good at remembering external procedures - how to drive a toolset touched 3 years ago, 

# Document and code APIs (automatically)
API documentation (eg. JSON RPC calls, XML) is always worth the price of admission as if it stops you having to look at internal code.  Better still, if you use a description language such as XML or JSON schema you can generate the documentation and the code for free!

# Provide Links not Descriptions
* the most useful documents provide links to where the code is not what the code is 

 


* use 
