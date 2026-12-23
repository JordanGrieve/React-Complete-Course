# React course projects

Sixteen projects I built while working through a React course, from August to December 2025.
They go from first components to testing. For what I build now, see
[my profile](https://github.com/JordanGrieve).

| Project | What it is | What it practises |
| --- | --- | --- |
| `01-starting-project` | A guide to React's main ideas | Components, props, state |
| `02-tic-tac-toe-starting-project` | Tic-tac-toe for two players | Lifting state up, working values out from state |
| `03-investment-calculator` | Shows how an investment grows each year | Forms, calculated results |
| `04-styling-react-components` | A sign-in form | Conditional CSS classes |
| `05-countdown-game` | Stop the timer at the right moment | Refs, portals |
| `06-project-management` | Projects and a to-do list. Every project currently shows the same tasks | Combining state, refs and portals |
| `07-old-shop` | A clothes shop with a cart | Context, reducers |
| `08-location-picker` | Choose places to visit, nearest first | Side effects, `localStorage`, geolocation |
| `09-quiz-master` | A timed quiz with a results page | Effects, timers |
| `10-counter` | A counter that logs what renders | How React updates the page |
| `11-food-order` | Order food, with a cart and checkout | Fetching data, custom hooks |
| `12-redux` | A counter, plus a sign-in form that isn't connected | Redux |
| `13-redux-advanced` | A shopping cart. Saving it isn't connected: the server address is blank | Redux Toolkit, async work |
| `14-react-router` | An events site | React Router loaders and actions |
| `15-Tanstack` | An events site where you can find, add, edit and delete events | TanStack Query |
| `16-testing-jest` | Small components with tests | Jest, React Testing Library |

## Run one

Projects 01 to 11 run on their own:

```bash
cd 05-countdown-game
npm install
npm run dev
```

`11-food-order` also needs its server running in a second terminal, from
`11-food-order/backend`:

```bash
npm install
npm start
```

**Projects 12 to 16 are here to read, not to run.** Their `package.json` files were never
added to the repo, so they can't be installed as they are.
