HANDLEBARS:

Handlebars.js is a popular templating engine that is powerful, simple to use and has a large community. 
It is based on the Mustache template language.

Adding it to your project
Adding handlebars to your project is pretty straightforward. Just go to  (Links to an external site.)
http://handlebarsjs.com/ (Links to an external site.) , and click the download button to get the latest 
version. At the moment of writing, this is version 2.0.0. Now all you have to do is to include the library 
in your html with a regular <script> tag.

You can also use a CDN-hosted version, which has the added benefit that the same file might be cached 
already in the visitor's browser, if it has been used by another website.

. Templates

Once you have the library in place, you can start writing templates. The recommended way of adding 
templates to your page is by including them in <script> tags with a special type.

2. Expressions

To build up from the previous example, any data that you print out in an {{ }} expression, will 
automatically get HTML escaped by handlebars

3. Context

Handlebars builds on the best features of Mustache (Links to an external site.). And one these is
 the concept of context - the object where properties you include in curly braces are looked up. 
Every template you write has a context.

4. Helpers

Handlebars doesn't allow you to write JavaScript directly within templates. Instead, it gives you 
helpers. These are JavaScript functions that you can call from your templates, and help you reuse 
code and create complex templates.

5. Block helpers

Block helpers (Links to an external site.) are just like the regular ones, but they have an opening 
and a closing tag (like the #if and #each built-ins). These helpers can modify the HTML and content 
they are wrapped around.


FLEXBOX:

The flexbox layout module aims at providing a more efficient way to lay out, align and distribute 
space among items in a container, even when their size is unknown and/or dynamic.

The main idea behind the flex layout is to give the container the ability to alter its items' 
width/height (and order) to best fill the available space (mostly to accommodate to all kind of 
display devices and screen sizes).