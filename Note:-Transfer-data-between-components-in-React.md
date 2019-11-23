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