## what are the hooks
> Hooks are a new feature addition in React version 16.8 which allow you to use React features without having to write a class.
>> Hooks don't work inside class

### 1. useState.
> const [count, setCount] = useState(0)

### 2.previous state
```
for(let i=0;I<5;i++){
   setCount(prevCount=>prevCount+1)
})
```

### 3.useState with object
> const [name, setName] = useState({firstName:'', lastName:''})
> setName({firstName:e.target.value}) ==> this will remove the lastName.
> this is because useState does not automatically merge the object. we have to do it manually when we change the object in useState
> So setName({...name, firstName:e.target.value}) is the correct

### 4.useState with array
> almost same with object.

### 5. useEffect
>this let us perform side effects in functional components
>it is a close replacement for componentDidMount, componentDidUpdate and componentWillUnmount
```
const [count, setCount] = useState(0)
usEffect(()=>{
    document.title = 'you clicked ${count} times'
})
```
> this runs both after the first render and after every update.

### 6. conditionally run effects
```
const [count, setCount] = useState(0)
const [name, setName] = usState('')
usEffect(()=>{
    document.title = 'you clicked ${count} times'
}, [count])
```

### 7. Run effects only once
```
const [count, setCount] = useState(0)
const [name, setName] = usState('')
usEffect(()=>{
    document.title = 'you clicked ${count} times'
}, [])
```

### 8.useEffect with clanup
```
usEffect(()=>{
    document.title = 'you clicked ${count} times'
    window.addEventListener('mousemove', logMousePosition)
    
    return () => {
        window.removeEventListener('mousemove', logMousePosition). 
    }
}, [])
```
> return function same with component unmounting

### 9.useEffect with incorrect dependancy

### 10. multiple useEffect
> if you have multiple effects to run make sure you separate them out rather than having all the code in a single useEffects

![](https://user-images.githubusercontent.com/3907357/91197397-3b751300-e736-11ea-9d04-0caebf8a2b8d.png)

### 11. Fetching data with useEffect
![](https://user-images.githubusercontent.com/3907357/91199299-ab849880-e738-11ea-8603-1a4572b28678.png)

### useContext Hook
> 1. make context and wrap provider with component in app.js
```
export const UserContext = React.createContext()
export const ChannelContext= React.createContext()

function App() {
  return (
    <div className='App'>
     <UserContext.provider value={'Vishwas'}>
       <ChannelContext.provider value={'Codevolution'}>
        <component>
       </ChannelContext>
     </UserContext>
   </div> 
```

> 2. apply the context to the component which context are needed.
```
import {UserContext, ChannelContext} from '../App'
function Component(){
  const user = useContext(userContext)
  const channel = useContext(ChannelContext)

  return (
    <div> {user} - {channel} </div>
  )
}
```
### useReducer
>useReducr(reducer(function), initialState)
>reducer function =>  newState = reducer(currentState, action)
>useReducer return => [newState, dispatch]
#### step of useReducer
> 1. start off by importing useReducer from react
> 2. within our component we call useReducer passing two parameter(reducer, initialState)
> 3. define reducer, initialState
> 4. call to useReducer returns a pair of values the current value of the state and dispatch method which is capable of accepting 
>.   an action to execute the code specified in render function

```
import React, {useReducer} from 'react'

const initialState = 0
const reducer = (state, action). ==> {
  switch(action) {
    case 'increment':
      return state + 1
    case 'decrement':
      return state - 1
    case 'reset':
      return initialState
    default:
      return state
  }
}

function CounterOne() {
  const [count, dispatch] = useReducer(reducer, initialState)
  
  return (
    <div>
      <div> Count-{count}</div>
      <button onClick={() => dispatch('increment')}> Increment </button>
      <button onClick={() => dispatch('decrement')}> Dcrement </button>
      <button onClick={() => dispatch('reset')}> Reset </button>
    </div>
  )
}
```

#### useReducer (complex state & action)

```
import React, {useReducer} from 'react'

const initialState = {
  firstCounter:0,
  secondCounter:10
}
const reducer = (state, action). ==> {
  switch(action.type) {
    case 'increment':
      return { ...state, firstCounter: state.firstCounter + action.value }
    case 'decrement':
      return { ...state, firstCounter: state.firstCounter - action.value }
    case 'increment2':
      return { ...state, secondCounter: state.secondCounter + action.value }
    case 'decrement2':
      return { ...state, secondCounter: state.secondCounter - action.value }
    case 'reset':
      return initialState
    default:
      return state
  }
}

function CounterOne() {
  const [count, dispatch] = useReducer(reducer, initialState)
  
  return (
    <div>
      <div> first Count-{count.firstCounter}</div>
      <div> second Count-{count.secondCounter}</div>
      <button onClick={() => dispatch({type:'increment', value:1 })}> Increment </button>
      <button onClick={() => dispatch({type:'decrement', value:1 }}> Dcrement </button>
      <button onClick={() => dispatch({type:'increment2', value:5 })}> Increment2 </button>
      <button onClick={() => dispatch({type:'decrement2', value:5 }}> Dcrement2 </button>
      <button onClick={() => dispatch('reset')}> Reset </button>
    </div>
  )
}
```

#### Multiple useReducers

```
import React, {useReducer} from 'react'

const initialState = 0
const reducer = (state, action). ==> {
  switch(action) {
    case 'increment':
      return state + 1
    case 'decrement':
      return state - 1
    case 'reset':
      return initialState
    default:
      return state
  }
}

function CounterOne() {
  const [count, dispatch] = useReducer(reducer, initialState)
  const [count2, dispatch2] = useReducer(reducer, initialState)
  
  return (
    <div>
      <div> Count-{count}</div>
      <button onClick={() => dispatch('increment')}> Increment </button>
      <button onClick={() => dispatch('decrement')}> Dcrement </button>
      <button onClick={() => dispatch('reset')}> Reset </button>
      <div> Count2-{count2}</div>
      <button onClick={() => dispatch2('increment')}> Increment </button>
      <button onClick={() => dispatch2('decrement')}> Dcrement </button>
      <button onClick={() => dispatch2('reset')}> Reset </button>
    </div>
    </div>
  )
}
```
#### useReducer with useContext
> Share state between components - Global state management
> useReducer + useContext

##### App.js
```
export const CountContxt = React.createContext()

const initialState = 0
const reducer = (state, action). ==> {
  switch(action) {
    case 'increment':
      return state + 1
    case 'decrement':
      return state - 1
    case 'reset':
      return initialState
    default:
      return state
  }
}

function App() {
  const [count, dispatch] = usReducer(reducer, initialState)
  return (
    <CountContext.Provider value={{ countState: count, countDispatch: dispatch }}>
      <div className='App'>
        <componentA />
        <componentB />
        <componentC />
     </div>
   <CountContext.provider>
  ) 
}

```
##### componentA.js
```
import React, { useContext } from 'react'
import { CountContext } from '.../App'

function ComponentA() {
  const countCountext = useContext(CountContext)
  return (
    <div>
      Component A
      <button onClick={ () => countContext.countDispatch('increment') }> Increment </button>
    </div>
  )
}
```
#### Fetching data with useReducer 
```
import React, { useReducer, useEffect } from 'react'
import axios from 'axios'

const initialState = {
  loading: true,
  error: '',
  post: {}
}

const reducer = (state, action) => {
  switch (action.type) {
    case 'FETCH_SUCCESS':
      return {
        loading: false,
        post: action.payload,
        error: ''
      }
    case 'FETCH_ERROR':
      return {
        loading: false,
        post: {},
        error: 'Something went wrong' 
      }
  }
}

functionDataFtchingTwo(){
  const [state, dispatch] = useReducer(reducer, initialState)

  useEffect(()=>{
    axios
    .get()
    .then(response => {
      dispatch({type:'FETCH_SUCCESS', payload: response.data})
    })
    .catch(error => {
      dispatch({type:'FETCH_ERROR'})
    })
  })
}


```

### useCallback

***

this will be used when we need to reuse the specific func.
this can be applied to onChange which used a lot in a state.
 
useCallback gives you referential equality between renders for functions.

Pass an inline callback and an array of dependencies. useCallback will return a memoized version of the callback that only changes if one of the dependencies has changed. This is useful when passing callbacks to optimized child components that rely on reference equality to prevent unnecessary renders (e.g. shouldComponentUpdate).
***









