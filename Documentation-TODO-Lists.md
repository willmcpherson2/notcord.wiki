# What are TODO Lists?
TODO Lists are common in programming comments for things that need to be done, and are compiled often with extensions to be able to be used effectively. They are native to most IDEs such as Intellij IDEA, Eclipse, PyCharm and more. 

# What are the different types?
There are many different types, with the most common types being `TODO` and `FIXME`. In this project we have also added `BUG` and `FEATURE` to denote things. The differences explained below:

### `BUG`
A `BUG` is an error with the programming that does something unexpected. This would be used for sections of code that do not fully work all the time, but work well enough to be getting on with. Example:
```javascript
// BUG: Clicking button only works on the 2nd click, due to how setState is async
<Button onClick={this.setState({ show: true })} variant="light">New Channel</Button>
```
These things do now break the program, but need to be fixed

### `FIXME`
Unlike a `BUG`, a `FIXME` tag is used when something is completely broken in the program. This is essential to be fixed in order for the program to be working completely. Example:
```javascript
 // FIXME: Remove rows because of bootstrap react bug with sidebars and div heights
  renderChannels() {
    return (
      this.state.channels.map((val, key) => {
        return (
          <Row key={key} className="max">
            <Button className="groupButton" variant="link" onClick={() => { this.handleSubmit(val) }}>{val}</Button>
          </Row>
        )
      })
    )
  }
```

### `TODO`
By far the most common one to use, the `TODO` tag is used to denote future work. This helps developers to be able to see what work still needs to be done, be it design work, or functionality. It organises it and prompts the dev to remember what he needs to complete here. Example:
```javascript
// TODO: setup a delay for the success message loading wheel
if (res === "Ok") {
  console.log(res)
  this.props.loggedIn(true)
  this.props.setView("dashboard")
} else {
  console.log(res)
}
```

### `FEATURE`
Finally, the `FEATURE` tag. This is used to denote a new feature yet to be implemented. This is usually something that would not be needed but nice to have, probably a design feature. Example:
```javascript
// FEATURE: create bootstrap alert for these
if (res === "Ok") {
  this.props.setView("dashboard")
} else if (res === "GroupAlreadyExists") {      
  console.log("GROUP ALREADY EXISTS")
} else {
  console.log(res)
}
```

# VS Code Extention
I highly recommend the VS Code Extension `TODO Tree` [seen here](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree). This is great because you can have custom colours. I have currently setup my todo tree with these colours and colour highlighting because it is much easier to see and worth with. I also have the TODO Tree List of items on my sidebar in the `Folder View`. If you want the same settings as me, copy this into the `settings.json` file:
```json
"todo-tree.highlights.useColourScheme": true,
"todo-tree.general.tags": [
    "BUG",
    "FIXME",
    "TODO",
    "FEATURE"
],
"todo-tree.highlights.backgroundColourScheme": [
    "red",
    "orange",
    "green",
    "blue",
    "indigo",
    "violet"
],
"todo-tree.highlights.customHighlight": {
    "BUG": {
        "icon": "bug"
    },
    "FIXME": {
        "icon": "flame"
    },
    "FEATURE": {
        "icon": "star"
    }
}
```