# Lesson PLan

**BEFORE START: Test that students can run this command: `npm install -g @angular/cli`. If they can't, then use personal PCs or focus on HTML/CSS for the day.**

The day can be split into 2 sessions: morning and afternoon. Below are lesson plans for a normal day and an alternative day.

## HTML and CSS Day

The focus is exclusively on HTML/CSS challenges without Angular. 

Brief lecture of HTML and CSS. Topics:

* Block vs Inline Elements
* CSS Selectors and the Box Model
* Positioning

**Tips**
- Always start with your HTML. Define the layout.
- Add CSS once you have a good foundation of HTML to work with.
- Simple == better
- Remember: a lot of what we do on the web is create illusions. Don't aim for literal things. Aim for "this does the trick".

### Browser Tools (We Do)

The goal is to familiarize them with how to develop and debug with browser tools. Features to cover:

- Inspector panel
- Console
- Elements and CSS editor

###  You Do

Learners will use the following resources (published in Learn) to complete the exercises:

* [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Properties_Reference)
* [CSS Tricks](https://css-tricks.com/guides/)

**1: Fix the Pet Love page (positioning)**

This provides some introduction to structuring the HTML on a page. Focus on:
- Positioning and alignment
- Smart use of semantic HTML

**2: Create a grid of shapes (html/css)**
Resource: https://css-tricks.com/the-shapes-of-css/

Before diving into CSS, they should do these warm-ups:
- [Flexbox Froggy](https://flexboxfroggy.com/)
- [CSS Diner](https://flukeout.github.io/)

The grid of shapes must include both hollow, filled, and combined versions. It must also have hover effects (student choice) for each shape. All primary geometric shapes from triangles to hexagon are required in addition to:
- trapezoid
- diamond
- parallelogram
- 6-point star
- semicircle

**3: Animated Diamond (Stretch Goal)**
Create a grid of 16 tiles that contains a diamond drawn across at least 9 boxes. The diamond must have a border and a gradient fill. Hovering over the grid should animate the whole diamond to rotate clockwise.

Any boxes that don't contain a part of the diamond should have a glowing 5 point start within it.

## Extra Challenges

All challenges live on a webpage dedicated to the relevant subject matter. For example, a page of flags should have information about the flags, and so forth. Beautiful pages only!

- CSS: Recreate a set of U.S. state flags 
- CSS: Recreate <this set> of icons.
- CSS: Recreate Reddit logo
- CSS: Create a house with windows and smoking chimney
- CSS: computer keyboard
- CSS: Student choice (give them a few minutes to research, and it must be approved by instructor before proceeding!)

Inspiration: https://www.bypeople.com/50-impressive-css-drawings/

## Guides

Things to cover in companion guide: 

- `Testbed.configureTestModule(options)`
- `fixture.nativeElement`
- `fixture.componentInstance`
- `fixture.detectChanges()`
- `compiled.querySelector(selector)`
- CSS: common properties
- CSS: positioning properties
- CSS: grid properties
- CSS: box model properties
- CSS: flexbox properties
- CSS: animation properties

### Good Links

- https://auth0.com/blog/angular-testing-in-depth-components/
- https://karma-runner.github.io/6.3/config/browsers.html
- https://dev-academy.com/angular-architecture-best-practices/#problems-of-scalability-in-front-end.
- [AOT Deep-dive](https://www.youtube.com/watch?v=anphffaCZrQ)
- [Flexbox Froggy](https://flexboxfroggy.com/)
- [CSS Diner](https://flukeout.github.io/)
- [CSS Challenges](https://css-challenges.com/)
