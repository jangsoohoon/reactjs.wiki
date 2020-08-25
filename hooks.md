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

![](file:///Users/byunghyunko/Downloads/React%20Hooks%20Tutorial%20-%2011%20-%20useEffect%20with%20incorrect%20dependency%20-%20YouTube%20%F0%9F%94%8A%202020-08-26%2000-46-29.png)





