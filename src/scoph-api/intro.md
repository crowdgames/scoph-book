# The Scoph Project

With TRRBT and the editor, you can build full games and test them in your browser. However the time will come where you need to run a TRRBT program outside of the browser.
**Scoph** solves this problem. Scoph is a Rust crate that acts as an embeddable interpreter for TRRBT. By exporting TRRBT programs as JSON files, you can run with Scoph in your 
own development platform of choice.

Scoph currently has two methods to be used in your project:
- Use as a regular rust crate
- Use as a C library

This section of the book shows you both ways of running a TRRBT game with Scoph.
