# Adding Certifications

## Quick Guide

1. Open `script.js`
2. Find the `certificationsData` array (around line 682)
3. Add a new object to the array:

{
  title: "Your Certification Name",
  organization: "Issuing Organization",
  date: "Month YYYY",
  icon: "fas fa-certificate", // Font Awesome icon
  type: "certification", // or "course" or "publication"
  link: "https://your-link.com" // Optional
}4. Save and push changes

## Available Icons

Use any Font Awesome icon class. Popular choices:
- `fas fa-certificate` - General certification
- `fas fa-graduation-cap` - Education/Course
- `fas fa-book` - Publication
- `fas fa-award` - Award
- `fas fa-trophy` - Achievement

## Notes

- Certifications automatically appear in the 3D carousel
- Cards are color-coded automatically
- Links open in new tab