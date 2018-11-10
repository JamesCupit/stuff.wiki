# Document "Just Enough" 
* Lots of time can wasted writing documents no-one reads. This is often because developers lack awareness of what their audience wants and resort to writing the code out again in a different language - using (eg.) English to describe (eg.) C++.  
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
* Items often describe themselves.  Why draw a relational database model when you can open it in Visual Studio?
* the most useful documents often provide links to _where_ the items are is not _what_ they are.  

# Document what isn't coded, not what is
* Developers are good at working what code does.  They are less good at remembering detail concerning 
** what tools it uses
** what 3rd party resources it depends on
** how to build it
** how to sell it to customers
** common faults, their symptoms and how to cure them

# Document structure not detail
* No product is without architecture but too much architectural documentation gets in the way 
-- you really want to maintain a class hierarchy diagram every time you add a new class?
* High-level documentation is, however, value for

** gaining a quick understanding of the system
** analysing dependencies and fragility (systems break at interfaces, components seldom break) 
** potential re-use at a later date






