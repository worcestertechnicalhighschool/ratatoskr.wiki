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

Expects the following values:

```
{
    should_lock_automatically: bool,
    auto_lock_after: ISO Timestamp (optional),
    name: string,
}
```

Creates a new schedule using the data given then redirects the user to the newly created schedule.






