# class ratatoskr.app.modles.Schedule(django.db.models.Model)

Schedule model

## Properties

- id: models.AutoField(primary_key=True)
- owner: models.ForeignKey(to=User, on_delete=models.CASCADE)
- name: models.CharField(max_length=64)
- is_locked: models.BooleanField()
- auto_lock_after: models.DateTimeField()
