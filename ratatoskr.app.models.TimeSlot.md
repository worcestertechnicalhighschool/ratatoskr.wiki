# class ratatoskr.app.models.TimeSlot(django.db.models.Model)

## Properties

- id: models.AutoField(primary_key=True)
- schedule: models.ForeignKey(to=Schedule, on_delete=models.CASCADE)
- time_from: models.DateTimeField()
- time_to: models.DateTimeField()
- auto_lock_after: models.DateTimeField()
- is_locked: models.BooleanField()
- reservation_limit: models.IntegerField()