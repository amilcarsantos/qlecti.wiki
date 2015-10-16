Welcome to the qlecti wiki!

Entry point:
```qml
 Qlecti.on(<Array|ListModel|Object>)
```

Special methods:
```qml
 .op()  // for modify operations
 .ret() // for return value methods
```

Example:
```qml
import "Qlecti.js" as Qlecti
 ...
  Button {
    text: "Click me"
    onClicked: {
      var firstName, lastName;
      message.text =''
      Qlecti.on(nameField.text.split(' '))
        .op().compact()  // remove extra spaces
        .first(function(k,v){
          firstName = v;
        })
        .last(function(k,v){
          lastName = v;
        })
        .one(function(k,v){
          message.text = "I need another name"
        })
        .empty(function(){
          message.text = "It's empty!!"
        });
      if (firstName && lastName) {
         print(firstName, lastName);
      }
    }
  }
```
