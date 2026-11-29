## How Python Stores Lists in Memory?

When you wrote features = [2.5, 5.0, 7.5, 10.0],

*what is your computer actually doing physically?*

Unlike low-level languages like C, Python lists are not contiguous blocks of raw numbers.

- **The Pointer Array:** Python is dynamically typed. A list in Python is actually an array of pointers (references pointing to different locations in the computer's heap memory).

- **The Object Overhead:** Every single number in that list (2.5, 5.0, etc.) isn't just a raw 64-bit float sitting in memory; it is a full Python "object" complete with type headers and reference counts.

- **The Cache Miss Bottleneck:** When your CPU tries to loop through that list, it has to jump around memory following pointers rather than reading a straight, continuous line of data. This causes CPU cache misses.

### Why does this matter for Machine Learning? 

This exact memory inefficiency is why raw Python is too slow for deep learning. 

It's why libraries like **NumPy** use **contiguous memory buffers where raw numbers sit side-by-side**, allowing the **CPU to ingest massive blocks of data into its cache in a single sweep.**
