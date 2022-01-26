Based on original specs from [this notion](https://www.notion.so/h4i/Form-creation-ab561f8da7f142dbb40594a8da1e8126).

What will be absolutely supported:
- Forms can be filled out anonymously if desired by admin
- Start with some generalized forms:
  - Waiver Sign Up
- Forms are tied to users
- admins can view a form submission

Once the generalized forms are done and if we have time (this is first thing to implement after finishing all MVP stuff):

Allow admins to make forms where they:
- have UI to make a form with custom fields that may be optional.
- fields have title, description, type
  - there may be limits on the type we support. The types will be selectable through a drop-down menu
- admins get emailed upon form submission

What won't be included unless time permits (in order of first to implement):
- admins can export the data as a CSV or excel file. CSV first
- viewing responses by questions
- copy of submission sent to form-filler-outer (lol)
- charts/graphs