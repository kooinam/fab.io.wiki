A controller is responsible for handling any request coming in and producing the appropriate output. Controller handles the folllowing:
* **Routings**

Fab.io's Routings utilizes Socket.io's **namespaces** features. According to Socket.io's [documentations](https://socket.io/docs/namespaces/), `a Namespace is a communication channel that allows you to split the logic of your application over a single shared connection.` Every single controller is dedicated to handle one module of your application like `chat`, `rankings` and such. 

To register a controller for one module, do the following:
```go
// create a controller class that implements RegisterHooksAndActions

// ChatController used for chat purposes
type ChatController struct {
}

// RegisterHooksAndActions used to register hooks and actions
func (controller *ChatController) RegisterHooksAndActions(hooksHandler *controllers.HooksHandler, actionsHandler *controllers.ActionsHandler) {
  // used for registering hooks and actions later
}
```
```go
// add the following to application entry point
fab.Setup()

// register controller for namespace chat
fab.ControllerManager().RegisterController("chat", &controllers.ChatController{})
```

* **Hooks and Actions**

_WIP_

* **Rendering Response & Error Handling**

_WIP_

* **Broadcasting Events**

_WIP_