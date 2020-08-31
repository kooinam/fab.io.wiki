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
  // used for registering hooks and actions later on
}
```
```go
// add the following to application entry point
fab.Setup()

// register controller for chat namespace
fab.ControllerManager().RegisterController("chat", &controllers.ChatController{})
```

***

* **Hooks & Actions**

After registering controller with channel, we proceed to register **hooks** and **actions** to respond to incoming requests like this.
```go
package controllers

import (
	"fmt"

	fab "github.com/kooinam/fabio"
	"github.com/kooinam/fabio/controllers"
	"github.com/kooinam/fabio/helpers"
)

// ChatController used for chat purposes
type ChatController struct {
}

// RegisterHooksAndActions used to register **hooks** and **actions**
func (controller *ChatController) RegisterHooksAndActions(hooksHandler *controllers.HooksHandler, actionsHandler *controllers.ActionsHandler) {
	hooksHandler.RegisterBeforeActionHook(controller.validateRoomID)

	actionsHandler.RegisterAction("Join", controller.join)
	actionsHandler.RegisterAction("Message", controller.message)
}

// validateRoomID will run before every controller action
func (controller *ChatController) validateRoomID(action string, context *controllers.Context) {
	roomID := context.ParamsStr("roomID")

	if roomID != "1" && roomID != "2" && roomID != "3" {
                // set error and halt controller action
		context.SetErrorResult(controllers.StatusError, fmt.Errorf("room is invalid"))
	}
}

// join used for player to join a room
func (controller *ChatController) join(context *controllers.Context) {
	roomID := context.ParamsStr("roomID")

	// leave all previously joined rooms, and join new room
	context.SingleJoin(roomID)
}

// message used for player to send message message to room
func (controller *ChatController) message(context *controllers.Context) {
	roomID := context.ParamsStr("roomID")
	message := context.ParamsStr("message")

	// broadcast message to room
	fab.ControllerManager().BroadcastEvent("chat", roomID, "Message", nil, helpers.H{
		"message": message,
	})
}
```

***

* **Request Parameters & Rendering Response & Error Handling**

A **context** is being passed down for one **controller chain ** from hooks to action to serve various purposes:  
**1. Retrieve Request Parameters**  
```go
roomID := context.ParamsStr("roomID")
```
**2. Render Response**  
```go
context.SetSuccessResult(helpers.H{
	"message": "success",
})
```
**3. Handle Error and Halt Controller Chain**  
```go
context.SetErrorResult(controllers.StatusError, fmt.Errorf("room is invalid"))
```
**4. Joining a room in Socket.io - [References](https://socket.io/docs/rooms/)**
```go
context.SingleJoin(roomID)
```
***

* **Broadcasting Events**

To broadcast event to a room
```go
fab.ControllerManager().BroadcastEvent("chat", roomID, "Message", nil, helpers.H{
	"message": message,
})
```