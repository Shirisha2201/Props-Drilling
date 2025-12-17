# Props Drilling Example

This project demonstrates props drilling in React.

## What is Props Drilling?
Props drilling happens when props are passed through components
that do not need them, just to reach a deeply nested component.

## Key Observation
- Component2 does not use any props
- Component5 does not use prop e
- Still, props must be passed through them

This makes the code harder to manage.

## Learning
- How props flow from parent to child
- Why props drilling is a problem
- Why Context API is needed
