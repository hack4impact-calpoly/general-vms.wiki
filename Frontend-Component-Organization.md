This is a description on how to **organize** the any frontend components. Let's take a form called a `VolunteerForm` for example.

VolunteerForm will be exported in a TSX file, `volunteer-form.tsx`, will have its style defined in an SCSS file, `volunteer-form.scss`, and a test file, `volunteer-form.test.tsx`. My goal here is to organize these files in a way that makes sense. To do this, make a new folder: `volunteer-form` and put those related files inside of it.

volunteer-form
- volunteer-form.tsx
- volunteer-form.test.tsx
- volunteer-form.scss

If we wanted to add further components related to the volunteer form, say a volunteer photo uploader that gets used in the volunteer-form, we can do this:

volunteer-form
- volunteer-form.tsx
- volunteer-form.test.tsx
- volunteer-form.scss
- volunteer-photo-uploader
  - volunteer-photo-uploader.tsx
  - volunteer-photo-uploader.test.tsx
  - volunteer-photo-uploader.scss

This draws inspiration from how Angular organizes components and I rather like it.