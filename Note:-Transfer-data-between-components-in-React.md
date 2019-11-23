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
//in child side, bind event, create a function to call father's function to handle event
...
onClick={this.handleClick.bind(this)}

handleClick () {
    this.props.deleteItem(this.props.index)
}
...


//handle event in father side, define correct function, and assign this function as props to child
...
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