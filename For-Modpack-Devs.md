## Adding your own custom Recipes
### Datapacks
Custom Recipes can be added via datapacks in JSON-Format. Create a JSON for each Recipe (Ressourcelocation: `data/metalworkingbench/recipes/YOUR_JSON`):
```json
{
  "type": "metalworkingbench:metalworking",
  "tool": {
    "item": "metalworkingbench:hammer"
  },
  "input": {
    "item": "minecraft:iron_ingot"
  },
  "result": {
    "item": "metalworkingbench:iron_plate",
    "count": 1
  }
}
```
### KubeJS
Or add recipes via KubeJS. 
```javascript
ServerEvents.recipes(event => {
    event.custom({
        type: 'metalworkingbench:metalworking',
        tool: {
            item: 'metalworkingbench:hammer'
        },
        input: {
            item: 'minecraft:iron_ingot'
        },
        result: {
            item: 'metalworkingbench:iron_plate',
            count: 1
        }
    });
});
```