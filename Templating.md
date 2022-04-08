With a templating language you ensure that you can make the HTML dynamic. You can use this language to put a “placeholder” in your HTML that is later filled with data from the database. Often you can also use loops and conditions with a templating language.

To decide which templating engine to use, I researched the three best known templating engines at the moment:
## EJS
| Pros: | Cons: |
| :-: | :-: |
| Easy to use and learn | Can be experienced as messy or difficult to read |
| Has a lot of users, easy to find a solution for your problem | Documentation can be difficult to understand |
| Quicker than Handlebars | 
| Tags can be changed |

## Handlebars
| Pros: | Cons: |
| :-: | :-: |
| Easy to read (difference between Handlebars and any other coding language is obvious) | Documentation can be difficult to understand |
| Easy to use and learn | Not able to calculate inside of the template |
| Has a lot of users, easy to find a solution for your problem |

## Pug
| Pros: | Cons: |
| :-: | :-: |
| Easy to learn | Has to be written very precisely |
| Easy to use in combination with PHP, Python and/or Java | HTML code has to be converted to Pug |

---

## Conclusion
I chose to go with Handlebars. Partly because I was influenced by my teacher, but mainly because it seems the easiest to use. 
I decided <ins>not</ins> to use Pug because I don't have the time to learn a whole new language. With Pug written off, I had to choose between Handlebars and EJS. I decided between the two of those based on tags. I find the {{}} tags from Handlebars easier to read than the <%= %> tags from EJS.

---

### Sources:
- _Comparing ejs vs. handlebars vs. jade vs. mustache vs. pug._ (n.d.). NPMCompare. Retrieved March 2, 2022, from https://npmcompare.com/compare/ejs,handlebars,jade,mustache,pug
- M. (2017, January 13). _Whats the best view engine for node.js (ejs , jade or handlebars)?_ The freeCodeCamp Forum. Retrieved March 2, 2022, from https://forum.freecodecamp.org/t/whats-the-best-view-engine-for-node-js-ejs-jade-or-handlebars/76192
- Potter, J. (n.d.). _ejs vs handlebars vs pug | npm trends._ NPM Trends. Retrieved March 2, 2022, from https://www.npmtrends.com/ejs-vs-handlebars-vs-pug