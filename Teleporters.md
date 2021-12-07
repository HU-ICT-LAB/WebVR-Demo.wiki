# Teleporters

To move the player from one location in the world to another we created teleporters. These teleporters are simple objects with an id and a target id. If you press the button in the teleporter you teleport from one teleporter to the other. 

To be able to use the teleporter we require the Button component/entity. 

## usage

```js
<script src="https://unpkg.com/aframe-aabb-collider-component@3.1.0/dist/aframe-aabb-collider-component.min.js"></script>
<script src="../scripts/push_button.js"></script>
<script src="../scripts/teleporter.js"></script>
```
To let the mouse work with the button of the teleporter we also need the cursor component on the scene
```js
<a-scene cursor="rayOrigin:mouse">
    ...
</a-scene>
```

Below we define a teleporter with an id and target_id as a entity.
```js
<a-teleporter
    teleporter_id="1" 
    target_id="2">
</a-teleporter>
```

Here we define a teleporter with an id and target_id using a component
```js
<a-entity 
    teleporter="teleporter_id: 1; target_id: 2;">
</a-entity>
```

| property       | description                                           | default       |
|----------------|-------------------------------------------------------|---------------|
| teleporter_id  | the id of the teleporter itself                       | 0             |
| target_id      | the id of the target teleporter                       | 1             |

