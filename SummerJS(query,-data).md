`SummerJS(query, data)`

**Description**: Intiates SummerJS. No changes to the input element are preserved, and content inside the element will remain the same.

**Parameters**:

`query` => The query selector for the SummerJS element. Catches an error if the element doesn't exist.

`data` => The given input data for SummerJS. ( Work in progress )

**Uses**:
```JS
SummerJS(".output")
SummerJS(".output", {
   audio: false, // Prevents audio from being played.
   frameRate: 30, // Sets the frameRate to 30 FPS.
   debug: true // Sets the debug mode to true.
   // These are not all the options, but only some of them.
})
let obj = SummerJS(".output")
```