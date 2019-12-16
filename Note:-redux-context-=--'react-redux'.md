# A. redux thinking 
### 1. 为了方便父组件给所有的子组件共享state数据
### 2. 为了防止数据混乱，规范数据修改模式，`dispatch`+`action`,只能用`dispatch`方式来修改共享的数据，严格匹配`action.type`
### 3. `getState()`+`dispatch()` => `store`
### 4. 为了能够在state数据变化后，自动通知各个子组件，引入订阅者模式，`listerners` => `store.subscribe()`
### 5. 为了提高性能，判断state是否发生变化时，引入共享结构的对象，避免没有修改过的数据被重新渲染
### 6. `pure function`: 
  + `state` + `stateChanger` => `reducer`(aReducer，bReducer...)
  + 其功能为`初始化state`，并`根据state和action计算`具有`共享结构的new state`

```
// 定一个 reducer 函数
function reducer (state, action) {
  /* 初始化 state 和 switch case */
}

// 生成 store 对象
const store = createStore(reducer)

// 监听数据变化重新渲染页面，调用store中的subscribe方法
store.subscribe(() => renderApp(store.getState()))

// 首次渲染页面-调用stroe中的getState方法
renderApp(store.getState()) 

// 调用store中的 dispatch方法了，页面自动更新
store.dispatch(...)

//An instant of redux
1.define a reducer and relative action
2.create a store
3.define a function to define an specific action to trigger the reducer and dispatch this action
4.define a function(eg: storeChange) to trigger the subscribe
...
constructor() {
    super()
    this.storeChange=this.storeChange.bind(this)
    store.subscribe(this.storeChange)
}
storeChange() {
    this.setState(store.getStore())
}
...

```

# B. context in React
## 1. define a context to share with childComponents from ancestor component
## 2. child get context by `this.context`
## 3. `static childContextTypes` && `static contextTypes` is compulsory 

```
// ancestor component
class Index extends Component {
  //assure context is strict at the ancestor side-compulsory
  static childContextTypes = {
    themeColor: PropTypes.string
  }
  
  //define contenxt from state
  getChildContext () {
    return { themeColor: this.state.themeColor }
  }
}

//child component
class Title extends Component {
  //assure context is strict at the child side-compulsory
  static contextTypes = {
    themeTypes: PropTypes.string
  }
  
  render() {
    return (
    <h1 style={{color: this.context.themeColor }}>
    Hello
    </h1>
  }
}

```

# C. redux-thunk-middleware
## 需要配置，createStore函数只支持两个参数，所以配置时，如果跟dev-tools的配置冲突，需要采用compose方法
```
import { createStore , applyMiddleware ,compose } from 'redux'  //  引入createStore方法
import reducer from './reducer'    
import thunk from 'redux-thunk'

const composeEnhancers =   window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ ?
    window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__({}):compose

const enhancer = composeEnhancers(applyMiddleware(thunk))

const store = createStore( reducer, enhancer) // 创建数据存储仓库
export default store   //暴露出去
```
## thunk 可以使得action被定义为函数，在createActions.js中去定义，例如axios等等

# D. redux-saga-middleware
## 与thunk类似
```
import { createStore , applyMiddleware ,compose } from 'redux'  //  引入createStore方法
import reducer from './reducer'   
import createSagaMiddleware from 'redux-saga' 
import mySagas from './sagas' 

const sagaMiddleware = createSagaMiddleware();

const composeEnhancers =   window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ ?
    window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__({}):compose
const enhancer = composeEnhancers(applyMiddleware(sagaMiddleware))
const store = createStore( reducer, enhancer) 
sagaMiddleware.run(mySagas)


export default store
```
## 新建`sagas.js`文件作为独立的业务逻辑文件

# E. React-Redux
## `Provider` 
## `connect(mapStateToProps,mapDispatchToProps)(UIComponent)`: 
+ connect的作用是把UI组件（无状态组件）和业务逻辑代码的分开，然后通过connect再链接到一起