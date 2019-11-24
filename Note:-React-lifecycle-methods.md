## 1. Initialization
+ set props and state

## 2. Mounting
+ componentWillMount()
+ render()
+ componentDidMount()

## 3. Updation
### 3.1 `props`
+ componentWillReceiveProps(): 第一次挂载时不执行，只有存在于DOM中时，才会被执行
+ shouldComponentUpdate(): must return a boolean value, could be benefit for optimize performance
+ componentWillUpdate()
+ render()
+ componentDidUpdate()

### 3.2 `state`
+ shouldComponentUpdate(): must return a boolean value
+ componentWillUpdate()
+ render()
+ componentDidUpdate()


## 4. Unmounting
+ componentWillUnmount()