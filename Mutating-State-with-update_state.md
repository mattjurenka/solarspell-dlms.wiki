Mutating state with normal React SetState has a number of issues.

1. setState works in an asynchronous fashion, where code run after the SetState call will not necessarily reflect the updated state. The way to run code after the state has actually been updated is to supply a callback function. Callback functions are being phased out for async/await because async/await is more developer friendly.
2. setState is difficult to use with nested state. If you just want to modify bar in the following:
```
interface State {
    foo: {
        bar: string
        baz: number
    }
}
```
Then you have to create a new foo object with the new bar, but you also have to include baz in the new object, along with every other attribute of foo.

The way we solve these two problems is by creating our own setState function, called update_state. update_state can be found in frontend/src/js/utils.ts. It combines the default setState with Immer's produce function, which achieves the desired functionality. Immer is a great library, but it can be complicated if you don't have any experience with functional programming.

The only thing you need to know is that to know is that update_state can be added to a class component like the following:
`this.update_state = update_state.bind(this)`

You have to specify the update_func type before the constructor as a class attribute type declaration
`update_func: (draft: COMPONENT_STATE_TYPE) => void) => Promise<void>`
where COMPONENT_STATE_TYPE is the type of the class component
```
this.update_state(draft =>
    draft.create_meta.type_name = "string value"
    draft.create_meta.is_open = true                                                      
}).then(() => {
    console.log("State is guaranteed to be updated in this block")
})
```