# app.models

All the models for our app. [Diagram](https://drive.google.com/file/d/1qi_vTKZiCYRzfoPfr2aJXTyHYvfwYq6p/view?usp=sharing)

## class Schedule(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- owner: models.ForeignKey(to=User, on_delete=models.CASCADE)
- name: models.CharField(max_length=64)
- is_locked: models.BooleanField()
- auto_lock_after: models.DateTimeField()
- calendar_id = models.CharField(max_length=1024)
- calendar_meet_data = models.JSONField()
### methods

### save(self, force_insert=False, force_update=False, using=None, update_fields=None)

An override to hook onto saving a schedule. Calls the appropriate function to create a calendar for the schedule.

## class TimeSlot(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- schedule: models.ForeignKey(to=Schedule, on_delete=models.CASCADE)
- time_from: models.DateTimeField()
- time_to: models.DateTimeField()
- auto_lock_after: models.DateTimeField()
- is_locked: models.BooleanField()
- reservation_limit: models.IntegerField()

### save(self, force_insert=False, force_update=False, using=None, update_fields=None)

An override to hook onto saving a timeslot. Calls the appropriate function to create/update an event for the schedule's calendar.

## class Reservation(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- name: models.CharField(max_length=747)
- time_slot: models.ForeignKey(to=TimeSlot, on_delete=models.CASCADE)
- email: models.EmailField()
- comment: models.CharField(max_length=256)

## on_timeslot_delete(sender, instance, \*\*kwargs)

Decorators:
 - @receiver(models.signals.post_delete, sender=TimeSlot)

Hooks onto each timeslot's delete signal after they are deleted. Deletes all events related to the timeslot.


