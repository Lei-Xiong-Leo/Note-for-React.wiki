```
constructor() {
    super()
    this.deleteItem= this.deleteItem.bind(this)
}

render() {
    return (
      {this.state.itemList.map((item, index) => {
          <ul key={item+index} 
              onClick= {this.deleteItem(index)}// 此处的写法，其返回值是函数的执行结果，而正确的是需要一个函数名,下面的错误信息没有直接的反应错误原因
// 这里报错，错误信息为: 'Cannot update during an existing state transition (such as within `render`). Render methods should be a pure function of props and state. '
              //option1: onClick= {this.deleteItem.bind(this.index)}
              //option2: onClick= {() => this.deleteItem(index)}
          >
              <li>
                  {item}
              </li>
          </ul>
        })
      }
    )
}
```