# Templating
With a templating language you ensure that you can make the HTML dynamic. You can use this language to put a “placeholder” in your HTML that is later filled with data from the database. Often you can also use loops and conditions with a templating language.

To decide which templating engine to use, I researched the three best known templating engines at the moment:
## EJS
Pros:
- Easy to use and learn
- Has a lot of users, easy to find a solution for your problem
- Quicker than Handlebars
- Tags can be changed

Cons:
- Can be experienced as messy or difficult to read
- Documentation can be difficult to understand

## Handlebars
Pros:
- Easy to read (difference between Handlebars and any other coding language is obvious)
- Easy to use and learn
- Has a lot of users, easy to find a solution for your problem

Cons:
- Documentation can be difficult to understand
- Not able to calculate inside of the template

## Pug
Pros:
- Easy to learn
- Easy to use in combination with PHP, Python and/or Java

Cons:
- Has to be written very precisely
- HTML code has to be converted to Pug

---

## Conclusion
I chose to go with Handlebars. Partly because I was influenced by my teacher, but mainly because it seems the easiest to use. 
I decided <ins>not</ins> to use Pug because I don't have the time to learn a whole new language. With Pug written off, I had to choose between Handlebars and EJS. I decided between the two of those based on tags. I find the {{}} tags from Handlebars easier to read than the <%= %> tags from EJS.