Welcome to the autoquiz wiki!

This is a tool I wish I had. Essentially, it's a website where you can load a piece of text, and find a summary of all the concepts in the piece of text. 

The backend is using the django framework, and is an app hosted on AWS served by nginx. 

- what kinds of inputs do we allow? for now lets just do tet
- what format shall we store the document in? Assume the document is small
enough to fit into memory, so just start with a string structure
- How is the data provided to the module? Assume there is a command line param
specifying the location of the file
- I've been stuck wondering what comes first -- do I build the scaffolding for
the project first, or should I do the research first, or start writing tests...
all this was overwhelming, so I just decided to go in whatever direction that
makes sense in the moment. I started by putting up the scaffolding, and that was
working up to a point, and then I was blocked because I didn't know what steps
were involved in the actual project, so I couldn't figure out how to modularize
any more. As I progressed, I realized that I need to investigate the underlying
function of the project before I should be thinking about how to modularize it.
From that, I learned that it would make most sense to structure this program as
a module that can be called by higher level functions, such as a web app or a
wrapper module.