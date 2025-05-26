Why should perfectly functioning hardware that costs (at least) 20USD be limited to running games?

The Cosmos window manager provides a way to develop general purpose software on Arcade devices, turning a game console into a pocket computer.

# Initializing the screen

First of all, we need a screen and a default palette to draw the background with. You normally don't need to define this (you should try to use `system.screen`), but if you still want to, you are doing a practice called "subscreening", which is needed when emulating multiple desktops.

```ts
let myScreen: Screen = new Screen(system.palette)
```

# Creating windows

The only components that can be added to a screen are `Window` objects.

In this example, two example windows will be created:

```ts
// Note that setting width or height to `0` will make the window fullscreen
let myWindow1: Window = new Window(system.palette, 0, 0, 0, 0, "My window!", imageX.font.SYS_4x8)
let myWindow2: Window = new Window(system.palette, 10, 10, WIDTH - 20, HEIGHT - 20, "My second window!", image.font8)
```

Then, a text label will be added to the second window:

```ts
// Note that the widget position is relative to the window's position
let myLabel: WLabel = new WLabel(system.palette, 0, 0, "Hello, World!\nNewlines are supported!", imageX.font.SYS_4x8)
```

Finally, the widgets will be bound to the windows and the windows to the screen:

```ts
let myLabel_id: number = myWindow2.add_widget(myLabel)
```

```ts
let myWindow1_id: number = system.screen.add_window(myWindow1)
let myWindow2_id: number = system.screen.add_window(myWindow2)
```

The following section is also required if you didn't use `system.screen`:

```ts
system.foreverEventListener.set_handler_at(new EventHandler(() => { myScreen.render(system.img) }), system.screenRenderer_id)
```