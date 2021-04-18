## Angular Day: Intro to Angular CLI
>Time: ~60 minutes

The day starts with an intro and live demo. The demo turns into a code along to build Team Dipper app together.

Post image of "It works/doesn't work ...why" in slack to kick off the theme of the day.

**Objectives:**
- Angular CLI: `ng new app` 
- Angular CLI: About `package.json` scripts
- Angular: app structure, file types (spec, html, ts) and naming
- Style: CSS (basics, grid, flex), HTML (structure, layouts)

### Part 1: Creat a new app (I Do)
>Time: ~5 minutes

This is the time to walk-thru the basic CLI commands for:
- creating an app
- running the app 
- running the tests

Create a demo throw-away app as the Team Dipper exercise is We Do.

### Part 2: File structure
>Time: ~5 minutes

Talk about the files generated for a new app. Explain:
- component file
- spec file
- HTML and CSS

Then move on.

### Part 3: Components and Templates
>Time: ~10-20 minutes

- Component decorator and its options
- How its displayed: index.html, partials with app.component.html
- Displaying data
- Testing the component

Then move on.

### Part 4: Tests
>Time: ~10 minutes

Have them run the tests. One should fail and they're going to fix it. First, explain:

- Test setup with test bed
- Component vs fixture
- Assertions and matchers
- [Test API Docs](https://angular.io/guide/testing)

### Build Team Dipper (We Do)
> Time: ~20 minutes

> NOTE FOR REMOTE COURSES: The app is trivial enough that we don't want to spend an hour on this, so keep this section as short as possible or break them into teams for 30 minutes to complete it on their own before rejoining main room.

Team Dipper is a web design firm that creates graphics for websites using only HTML/CSS! They need to update their homepage with some examples of the work that they do.Your task is to help them in this endeavor!

Instructor will build the same app alongside the students. Create the Team Dipper app as a class. Activity prompts:

1. Change the component selector
2. Change the title property on the component
3. Change some html and css

Now it's time they finish on their own. Pair up!

## Normal Afternoon: Team Dipper (You Do)

Learners will continue to build the Team Dipper app. However, the goals will shift to focus on HTML/CSS. 

**Objectives**:

- Complete CSS Diner and Flexbox Froggy
- Add the Ursa Major constellation to the landing page using HTML/CSS
- Ursa should adapt to fit screen size and scale proportionally
- Add any of the CSS challenges below!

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
