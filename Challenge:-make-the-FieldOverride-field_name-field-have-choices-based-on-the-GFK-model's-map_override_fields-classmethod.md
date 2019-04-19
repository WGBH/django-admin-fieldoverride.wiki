This is as-yet an unsolved problem.

The issue seems to revolve around the situation than when the Admin user goes to set an instance of FieldOverride, nothing in the model instance is set, so there's no way to "get" from the FieldOverride instance in the FieldOverrideModelInline admin class to the GFK model.

The desired behavior is:

1. Get the list of allowed fields from the GFK model map_override_fields @classmethod.
2. Set the "choices" for the FieldOverride instance to the field_name list that is returned.

At present, you get an empty CharField to enter in the field_name, and that "works" insofar as if you enter in a valid field_name it will store it.  However you can enter in ANYTHING, which isn't problematic in that the mixin (as it was intended) would just set context that way, but it's just NOT "clean".

HOWEVER, an unintended side-effect to this is that if you DO enter in something that is not in the "expected field_name" list, we COULD use that as a way to put things in the view context to allow for per-object "customization", although that also requires using those context keys in the template somehow (so it might not be particularly useful).  In any case, if we are able to get the drop-down to work, AND we wanted this weird "extra" customization, it could be done with a separate form/inline or another field in the FieldOverride for "very custom field name that isn't associated with anything in the model".

(Even better would if the dropdown populated the field_name field - then NOT using the drop-down provides the extreme customization functionality.)

## Wait - did I just come up with a way around this?
OK - so let's pretend that the FORM has a JS-created dropdown that on select() populates the field_name field in the form.

THEN can we create the drop-down OUTSIDE of the Inline entirely?  If we create a script that can somehow access the parent (GFK) model's  map_override_fields @classmethod, then we don't have to go through the drilling through the GFK, etc.   The FieldOverride class JUST stores the field_name as a CharField; it does NO checking post-table-insertion to see if that field_name exists (e.g., if at some point the overridden field is removed from the parent model, it wouldn't know about that).   

This could create a "messy" database table, but that sort of cruft happens elsewhere, which I probably will never lose sleep over.   The frequency of there even BEING field overrides is not that high (prob. a fraction of a percent of records in models using it).

Hmmmm.