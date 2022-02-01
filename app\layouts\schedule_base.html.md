# Layout app/layouts/schedule_base.html

Extends app/layouts/base.html

Base template for schedule pages. Handles logic for schedule management. All the blocks are children of a form that is responsible for sending data to timeslot management views.

## block schedule_head

Head of the schedule card.

## block schedule_body

Body of the schedule card. 

Provides a v-scope:

```javascript
{ counter: 0 }
```

