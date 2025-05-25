# What is Cosmos?

Cosmos (**C**omplete **O**perative **S**ystem **M**odification and **O**ptimization **S**uite) is an API that completely reworks MakeCode Arcade's vanilla experience with system overlays, more tools, access to serial protocols, window management, custom error reporting, debug features and much more.

# How does it work?

## System overlays

Some default functions and classes are overwritten to optimize and extend them. These additional options are always optional, making compatible any other extension that relies on them.

## More tools

When a feature that we consider essential isn't available in the vanilla MakeCode Arcade it gets added under the feature's category's namespace followed by an `X` (take for example the entire Font library, which is found in the `imageX` namespace).

## Access to serial protocols

Support for UART, I2C, SPI and more protocols is added for the devices that support it. This is mainly done with the [edge-connector](https://arcade.makecode.com/reference/edge-connector/) extension, avoiding compatibility issues.

## Window management

Interactable windows can now be dynamically created and modified to one's liking.

## Custom error reporting

Tired of debugging your code by trying to guess the cause? Forget about it with custom error classes.

## Debug features

Enable debug features to read important system operations like resource allocation and event handling.

## Palette management

Define infinite 3-color palettes and use up to 5 at the same time to draw anything, or switch back to the default 16-color palette if the full range of colors is required.