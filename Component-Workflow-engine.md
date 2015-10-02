Form should support workflow configuration to move document through some sequential process. All form expressions should have access to current workflow state to be capable to change control visibility state based on current workflow state.

This configuration should describe steps which document should move through.
Simple workflow example:

```javascript
{
  workflow: {
    'first': { next: 'second' },
    'second': { previous: 'first', next: 'third' },
    'third': { previous: 'third' }
  }
}
```