# app.models

All the models for our app. [Diagram](https://drive.google.com/file/d/1qi_vTKZiCYRzfoPfr2aJXTyHYvfwYq6p/view?usp=sharing)

## class Schedule(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- owner: models.ForeignKey(to=User, on_delete=models.CASCADE)
- name: models.CharField(max_length=64)
- is_locked: models.BooleanField()
- auto_lock_after: models.DateTimeField()


## class TimeSlot(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- schedule: models.ForeignKey(to=Schedule, on_delete=models.CASCADE)
- time_from: models.DateTimeField()
- time_to: models.DateTimeField()
- auto_lock_after: models.DateTimeField()
- is_locked: models.BooleanField()
- reservation_limit: models.IntegerField()

## class Reservation(django.db.models.Model)

### Properties

- id: models.AutoField(primary_key=True)
- name: models.CharField(max_length=747)
- time_slot: models.ForeignKey(to=TimeSlot, on_delete=models.CASCADE)
- email: models.EmailField()
- comment: models.CharField(max_length=256)
