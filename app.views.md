# app.views

All the views in the app

## index(request)
### /

Template: `app/pages/index.html`\
Methods: GET

### GET

The index for the website. Displays every schedule.

## create_schedule(request)
### /create-schedule

Template: `app/pages/create_schedule.html`\
Methods: GET, POST

Raises `PermissionDenied` if not authenticated.

### GET

The form for creating a timeslot.

### POST

Expects the following data:

```
should_lock_automatically: bool
auto_lock_after: ISO Timestamp (optional)
name: string
}
```

Creates a new schedule using the data given then redirects the user to the newly created schedule.

## schedule(request, schedule_id)
### /schedule/<int:schedule_id>

Template: `app/pages/index.html`\
Methods: GET

### GET

Displays to the user every day there are timeslots. Each card links to their corresponding schedule-day page. Has a form used by the owner for locking/deleting/editing their timeslots.

## schedule_day(request, schedule_id, date)
### /schedule/<int:schedule_id>/<datetime:date>

Template: `app/pages/index.html`\
Methods: GET

### GET

Displays every timeslot for the given day. Each timeslot card links to their corresponding reservation form.


## schedule_edit(request, schedule_id)
### schedule/<int:schedule_id>/edit

Template: N/A\
Methods: POST

Raises `PermissionDenied` if the user is not the owner of the schedule.
Raises `UnsupportedOperation` if the request method is not POST.

### POST

Expects the following data:

```
timeslot_id: int list
timeslot_date: ISO 8601 date list
action: "lock" | "unlock" | "delete"
next: url path string
```

Performs the given action on each of the timeslots given, then redirects the user to the path specified by `next`.


