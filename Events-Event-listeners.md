In this specific example two functions are required to run when the button A is pressed: `myFuncA` and `myFuncB`.

The first thing we need to define when using the Cosmos event system is one or more event listeners. We then bind them to the `onEvent` functions and run every event handler in their list:

```ts
let controllerEventListener: EventListener = new EventListener()
controller.anyButton.onEvent(ControllerButtonEvent.Pressed, () => { controllerEventListener.handle_events() })
```

Next, we will need to register one `EventHandler` for each function to the `EventListener` object and save their IDs in case we want to later remove them:

```ts
let myFuncAEventHandler_id: number = controllerEventListener.add_handler(new ControllerEventHandler(controller.A, ControllerButtonEvent.Pressed, () => { myFuncA() }))
let myFuncBEventHandler_id: number = controllerEventListener.add_handler(new ControllerEventHandler(controller.A, ControllerButtonEvent.Pressed, () => { myFuncB() }))
```

In this case the `ControllerEventHandler` is what suited our needs better because it supports filtering by which button has been pressed and in what way (pressed or released) before running our functions. If you can't find the `EventHandler` class you need, define a new one:

```ts
class MyEventHandler extends EventHandler {
    confirm: boolean
    constructor(confirm: boolean, handler: () => void) {
        super(handler)
        this.confirm = confirm
    }

    run() {
    if (this.confirm) {
        super.run()
    }
}
```