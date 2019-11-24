## 1. Initialization
+ set props and state

## 2. Mounting
+ componentWillMount()
+ render()
+ componentDidMount(): usual call `axios` at this phase

## 3. Updation
### 3.1 `props` update
+ componentWillReceiveProps(): 第一次挂载时不执行，只有存在于DOM中时，才会被执行
+ shouldComponentUpdate(nextProps, nextState): must return a boolean value, could be benefit for optimize performance
```
...
// a usual necessary performance optimization
shouldComponentUpdate(nextProps, nextState) {
    if (nextProps.content !== this.props.content) {
        return true;
    } else {
        return false;
    }
}
...
```
+ componentWillUpdate()
+ render()
+ componentDidUpdate()

### 3.2 `state` update
+ shouldComponentUpdate(): must return a boolean value
+ componentWillUpdate()
+ render()
+ componentDidUpdate()


## 4. Unmounting
+ componentWillUnmount()