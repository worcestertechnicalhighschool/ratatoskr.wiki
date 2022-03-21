
# app.converters

Module containing all URL converters.

## DateConverter

Registered as "datetime".

Usage: "/path/whatever/\<datetime:some_name\>"

Converts an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date into a datetime object.

## create_model_converter(model_class, regex)

Returns a converter class for the given model to be used to automatically fetch the model from the database, saving one line of code used for fetching from the database. If the model does not exist, the converter raises an Http 404.

Registered Converters:
- reservation
- timeslot
- schedule
