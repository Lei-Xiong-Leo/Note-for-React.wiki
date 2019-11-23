# From father to child
1. the `props` approach
```
//father side: assign this.state.data as a props when using Child
...
render() {
    return (
        <Child
            data={this.state.data}
        />
    )
}
...

//child side: receive a props named data, and use it directly
...
render() {
    return(
        <div>{this.props.data}</div>
    )
}
...
```


# From child to father
1. `props` approach
```
//in child side, bind a onClickevent
//then, create a function to call father's function to handle event
...
onClick={this.handleClick.bind(this)}

handleClick () {
    this.props.deleteItem(this.props.index)
}
...


//in father side, create a correct function to response click event
//and assign this function as props to child with `bind(this)`
...
deleteItem(index) {
    let newData=this.state.data
    newData.splice(index, 1)
    this.setState({
        data: newData
    })
}

render() {
    return (
        <child 
            index={this.state.data.index}
            data={this.state.data}
            deleteItem={this.deleteItem.bind(this)}
        >
    )
}
...
```