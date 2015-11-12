Components also should allow describe handlers to control events, e.g. click on button or change on input field. Actions should be described inside "action" property at the root of component declartion:

### Component Action properties:
- name - action name to be executed when field action occurs
- confirmarion - confirmation message to be showed before action executing. User should allow or decline executing

### Component Action example:
```javascript
{
  name: 'saveButton',
  ui: {label: 'Save form'},
  action: {name: 'save'}
}
```