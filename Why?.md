You might be wondering why I made Runiq. Firstly, for the challenge. Runiq went through many iterations of design/implementation, and although it isn't perfect, figuring out how to build it with both consistency and minimalism was both difficult and mind-expanding.

Second, for learning's sake. I've been interested in Lisp, functional programming, and the under-the-hood implementation of programming languages in general for a while, but never felt like I had gotten an intuitive understanding of how they worked. This project was eye-opening. I strongly recommend embarking on a similar project for anyone who is also curious about these things.

Finally, I made Runiq because I believe it can power some potentially awesome applications. Here are a few use cases that Runiq could be a good fit for:

* You want to give your semi-technical colleagues a simple way to customize the algorithms that have a direct impact on their jobs, with minimal setup or learning overhead.

* You want to build an app or game that runs code snippets created by users/players, without having to worry about sandboxes, VMs, or infinite loops. (You need a portable, DSL that you can safely time out or short circuit when a certain debt threshold is reached, with the option to be Turing complete or not.)

* You want to quickly create a proof-of-concept of an async algorithm or transformations of a complex data structure based on data fetched and collated from many separate sources.
