# What to test 

This document clarifies what aspects of a code base to test. 

## Front-end 

For front-end (UI) codebases, you **must avoid** testing the following: 
- **API calls**: the component that executes the call (typically classes that extend `TotoAPI`). These components are too simple to require testing. 
- **Data objects**: whether it is Transfer Objects or any domain Entity. This includes the parsing and constructors. These are too simple to require testing. Only test a data object if there is specific business logic in it.
- **Extremely simple code**: whenever a function is less than 5 lines of code testing is overkill. Only test small functions if they provide a critical aspect of the application, i.e. if the function provides a function that if not implemented properly would block the application flow.
- **Rendering**: never render a component in a test and assert on its output, with any tool (`renderToStaticMarkup`, Testing Library, snapshots). This includes texts, icons, CSS classes, aria attributes, number of elements, and loading, error and empty states.

If a component contains real logic (e.g. filtering, grouping, state transitions, keyboard navigation), move that logic to a plain function or class and test that. If there is no such logic, write no test.

**Check before writing a UI test**: would it fail if I changed a label, an icon or the layout on purpose? If so, do not write it.

## Back-end microservies
- **Data objects**: whether it is Transfer Objects or any domain Entity. This includes the parsing and constructors. These are too simple to require testing. Only test a data object if there is specific business logic in it.
- **Store objects**: objects that just integrate with Mongo. Do not test those **unless** they have some business logic embedded. Most of the time a `Store` object is just an interface to the database and has very simple functions that mostly perform simple queries or DB operations. Tests for those functions should be avoided. Reserve tests for functions that have business logic that generate queries or ops a bit more complex.