Component Validation engine is used to apply all user specific validation logic or data restrictions before form processing. Data bounded components should pass validation check before action executing to ensure data validity. System should have support to apply generic validators like "required" and should be open to add custom.

### Component Validation generic properties
- required - used to ensure data was entered in this contol
- min - allow to specify min boundaries for data
- max - allow to specify max boundaries for data

### Component Validation example
```javascript
{
  binding: 'country.name',
  ui: { label: 'Contry name' },
  validation: { required: true }
}
```