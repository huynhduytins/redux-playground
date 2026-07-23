# my playground with redux

WHY REDUX?

While there are many libs to solve state management issues in React app, I think Redux remains a top choice for large-scale applications. Despite its configuration is quite cumbrous, but it excels in several key areas:
1. Strict architecture:
   it force data follow one-way data flow: View -> Action -> Reducer -> Store -> View (this constraint ensuring consistent, easy to track code across large development team.
2. Seprate bussiness logic from UI: it makes components lightweight, easier to test and reusable.
3. Powerfull ecosystem and debugging: Redux Thunk, Saga and Redux Devtool.
4. RTK query: it provides a powerfull data-fetching and caching strategy.
