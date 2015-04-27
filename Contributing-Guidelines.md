## Guidelines

The cliffnotes philosophy is all about cutting down the content keeping the guides **lean and practical**. In particular:

 * **Don't** include long preambles, blocks of text or extensive vocabulary lessons
 * **Do** focus on the **practical** and be to-the-point
 * **Do** include screencaps and images (and even video) that supplements the content 
 * **Do** discuss third-party open-source libraries that save you tons of time
 * **Do** put the code blocks first. **Always include practical code samples**
 * **Don't** use elaborate examples that take way too much time to understand.
 * **Do** mention the implications and practical conclusions you've made

## Principles

The most important thing is to **save people as much time as possible**. Include the maximum amount of useful code that we can in the smallest amount of space and 90% should be code in most cases. A few key principles to keep in mind:

 * Have short introductions that explain the reason why the concept matters
 * Always share references at the bottom of the guide that cites all sources
 * Feel free to use gists for large bodies of code you want to link to

## Missing Topics

Check the [issues](https://github.com/codepath/nodejs_guides/issues) for this repository to see what types of contributions would be most impactful. In particular, I will [maintain an issue](https://github.com/codepath/nodejs_guides/issues/1) that contains the most important missing topics. Also look for items in the cliffnotes with the **Needs Attention** mark which indicates the guide needs some love.

## Code Samples & Package Recommendations

There're 3 guidelines when providing code samples or alternative package recommendations: 

1. In general, all code samples should follow the base recommendations for the class. Bas recommendations are chosen on the basis of 1 of 2 conditions:

  - >80% adoption within the community (e.g., `express`, `passport`)
  - Language features that will eventually be idiomatic (e.g., `Promise` & `async/await`)

1. Alternatives to the above should only be mentioned in name and link and only when pertinent. (e.g., The Rendering Guide links to rendering engine alternatives)

1. Utility libraries are libraries chosen consistently for the purpose of continuity to complete projects. They are not necessarily heavily adopted, but for the purpose of avoiding information overload, it is best to not ever provide links to alternatives except in a guide discussing the topic directly (e.g., `bluebird`, `bcrypt`, `mongoose`, `ejs`, etc...). Instead, provide a link to the relevant guide discussing alternatives, or to the Recommended Packages Guide.