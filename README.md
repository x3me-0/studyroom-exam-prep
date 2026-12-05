# Studyroom

A browser-based study app for organizing course materials and preparing for exams. Create multiple courses, drop in files or folders, review generated notes, and practice with multiple-choice and short-answer questions.

## Run locally

Open `index.html` in a modern browser. Add a course, then choose files or a folder containing PowerPoint (`.pptx`), PDF, Word (`.docx`), text, Markdown, CSV, or HTML files. The app saves courses and extracted text in the browser's local storage.

## Notes

- Course files are processed in the browser and are not included in this repository.
- Readers for PowerPoint, Word, and PDF are loaded from public CDNs when needed, so an internet connection is required for those formats.
- Notes and questions are generated from extracted text using lightweight in-browser rules. Review generated material against your class materials.
- Each browser profile stores its own course data; clearing site data removes saved courses.

## Publish with GitHub Pages

In the repository settings, choose **Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save. GitHub will provide the published site address after deployment.
