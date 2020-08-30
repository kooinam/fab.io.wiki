A controller is responsible for handling any request coming in and producing the appropriate output. Controller handles the folllowing:
* **Routings**

Fab.io's Routings utilizes Socket.io's **namespaces** features. According to Socket.io's [documentations](https://socket.io/docs/namespaces/), `a Namespace is a communication channel that allows you to split the logic of your application over a single shared connection.` Every single controller is dedicated to handle one module of your application like `chat`, `rankings` and such. 

To register a controller for one module, do the following:
```go
fab.Setup()

fab.ControllerManager().RegisterController("chat", &controllers.ChatController{})
```

* **Hooks and Actions**

_WIP_

* **Rendering Response & Error Handling**

_WIP_

* **Broadcasting Events**

_WIP_