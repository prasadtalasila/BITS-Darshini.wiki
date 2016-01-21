# Trailing Whitespaces

This is one of the worst coding style error that there is! At least that's what they tell you when you are a rookie coder in companies like Amazon or Google and so on. It should always be kept in mind that whatever code you write, people will be collaborating with you and will most likely change things in your code. If the guy who just got handed your code to work on has to clean up your trailing whitespaces as the first job then certainly his expression will be of a frown and not awe for your clever use of data-structures.

So **please avoid trailing whitespaces** at any cost! You can use code formatters to arrange your code neatly and avoid having those whitespaces before committing your code. Here is an example of using default [code formatter in Eclipse](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-formatter.htm).


# Tabs Vs. Spaces

This is a much debated topic about coding style. Although most people prefer to put equivalent number of spaces (either 4 or 8. Exactly how much is a topic of debate which is older yet!). In some enterprise development environments they insist on it. One of the chief reasons behind this is since most of the code written today is targeted to be multi-platform-compatible code, each platform will interpret a tab differently. Result of this would be an incomprehensible code on certain systems which is certainly no joy to look at! This project follows _1 Tab == 4 Spaces_ convention.