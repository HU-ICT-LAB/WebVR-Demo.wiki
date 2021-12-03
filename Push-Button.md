# Push Button

For interaction with the user we created a button component. This button component can be used in VR and in regular desktop mode.

The button emits an event on objects that have the button_listener component and where the button_channel is the same as that of the button. It emits events when it is pressed and when it is released. Use the button only in a empty a-entity as it will generate its own model.

```js
<a-entity button="button_channel: channel_1; 
    event_start: button_1_pressed; 
    event_stop button_1_released; 
    button_color: #FF0000; 
    base_color: #0000FF;">
</a-entity>
```
```js
<a-entity button_listener="button_channel: channel_1"></a-entity>

```
![Button_Released](https://cdn.discordapp.com/attachments/892410436081831986/916285194393251911/button_released.png)
![Button_Released](https://cdn.discordapp.com/attachments/892410436081831986/916284518120456232/unknown.png)
