> https://github.com/peter-mouland/react-lego/compare/react-router-4

[react-router v4](https://github.com/ReactTraining/react-router/tree/v4.0.0-2) is an interesting improvement over v2 (looks like v3 was never released) in that it no longer has a traditional API.  The only way to intereact with it is via JSX components and props.

This essentially means, where previously you might have tested the router using : 

```js
import { createMemoryHistory } from 'react-router';
const history = createMemoryHistory();
history.push('/')
```

you must now do something that is more inline with the JSX world that you will be using it in : 

```jsx
import { MemoryRouter } from 'react-router';
mount(<MemoryRouter location="/"/>)
```

This change in the way of using react-router has had some benefits in that the real-world apps i've been using it have had the code-base reduced, and I think, simiplified.


checkout the [comparison between react-router v2 and v4](https://github.com/peter-mouland/react-lego/compare/react-router-4)