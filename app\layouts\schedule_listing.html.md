# Layout app/layouts/schedule_base.html

Extends `app/layouts/base.html`

Base template for schedule listing pages. Handles logic for schedule management. All the blocks are children of a form that is responsible for sending data to timeslot management views.

## block schedule_head

Head of the schedule card.

## block schedule_body

Body of the schedule. Provides the following v-scope:

```javascript
{
    checked: Array.from(document.querySelectorAll('#timeslot-body input[type=checkbox]'))
                        .filter(x => x.checked)
                        .length,
    shiftClicked: []
}
```


