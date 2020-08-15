Fab.io's Actor Model has the following features:

* **Event Driven**

Every actor has an execution context and address (mailbox). Instead of calling methods, an actor carry out a delegated task upon receiving event in execution context.
* **Loop Based**

Every actor runs its piece of logic in an infinite game loop while it's active. An actor receives an `Update` event every second. To register an action to respond to the respective event, do the following:
```go
// RegisterActions used to register actions corresponding to events received by actor
func (bot *Bot) RegisterActions(actionsHandler *actors.ActionsHandler) {
	actionsHandler.RegisterAction("Update", bot.Run)
}

// Run used to run bot logic regularly 
func (bot *Bot) Run(context *actors.Context) error {
	var err error

	// bot do something

	return err
}
```
* **Synchronized**
* _Distributed_

## Getting Started

WIP