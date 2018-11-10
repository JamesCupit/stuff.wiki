# Document "Just Enough" 
* Lots of time can wasted writing documents no-one reads. This is often because developers lack awareness of what others need and resort to writing the code out again in a different language - using (eg.) English to describe (eg.) C++.  

* Code should be as self-documenting as possible, with
** full meaningful names for directories, files, classes, methods and variables without abbreviation. 
** including units of measure when relevant.  For example velocity_in_m_per_sec, compute_length_in_pixels().
** nice formatting
** short files and method lengths that nicely formatted and readable on one page

* Over commenting is detrimental but some comments are useful, however, to remind how tricky things are done. Use discretion.

* Document APIs not internals

** Interface methods should always be commented with pre- and post-conditions on their input an outputs. For example:

`// pre: i must have been obtained through a call to renderer:load_image(), data must not be an empty list`
`// post: the image's buffer is left unmodified`
`// returns: the size of the image rendered with the field data supplied. If data for a field is not supplied, the field is rendered with its default value`
`size renderer::measure_in_himetric(image::handle i, list<field_data>* values)`


* Provide Links not Descriptions
 


* use 
