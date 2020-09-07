~/src/cpp/Edit contains a fully functional editor implemented using ncurses library.

However, with some of the overhead added to fix SSH security exposures some functions are no longer instantaneous when using remote terminal editing. It seemed like a good time to try something new and different, so a rewrite using some graphic API seemed in order. This turned out to be more challenging than expected. I first attempted to use Qt. However, many of the sample programs simply didn't work. What did work didn't work robustly. It seemed like the program output was XML rather than code, so it was hard to understand.

I switched to an XCB-based approach. XCB is challenging to use also, but at least it's C++ compatible. Its main problem is a lack of documentation. At least the sample programs worked, so there was a place to start. It didn't take too long to create a simple window that displayed text, and performance was pretty good even without any buffering. It took a while and a lot of experimenting to get screen resizing to work.







