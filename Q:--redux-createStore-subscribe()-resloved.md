```
function createStore (reducer) {
    let state = null
    const listeners = []
    const subscribe = (listener) => listeners.push(listener)//define the subscribe function
    const getState = () => state
    const dispatch = (action) => {
        state = reducer(state, action) 
        listeners.forEach((listener) => listener())  //把每个listener的变量名，转成listener方法名，并运行 
    }
    dispatch({})//initial state 
    //返回一个对象，其中有三个方法，getState() and dispatch(action)， subscribe(listener),需要通过`store.`来调用
    return { getState, dispatch, subscribe }
}
...

//the whole arrow function is the argument of subscribe function
store.subscribe(() => { 
    const newState = store.getState()
    renderApp(newState, oldState)
    oldState = newState
})
```