# DualLeaf (v2)

DualLeaf is a bilingual reading website for Grades 8–12 students featuring public domain English short stories paired with Simplified Chinese (`简体中文`) translations. It uses a warm cream and white visual design, book-style serif typography, whole-page language switching, live search filtering, a side-by-side reader mode, reading comfort controls, progress tracking, and bilingual vocabulary lists—with no chat panel.

## Features

- **Public Domain Stories (Grades 8–12):** Six curated short stories out of copyright and free to share (O. Henry, Saki, Anton Chekhov, W. W. Jacobs, Katherine Mansfield, and Guy de Maupassant).
- **Whole-Page Bilingual Switching:** Toggle between English and Simplified Chinese (`简体中文`) across UI labels, search text, story cards, vocabulary lists, and the reader view.
- **Side-by-Side Reader Mode:** Switch between single-language reading and parallel English / `简体中文` paragraphs inside the reader view.
- **Reading Comfort Controls:** Adjust text size (`A-` / `A+`) and toggle between warm cream (`#fdfbf7` / `#ffffff`) and soft sepia (`#f5ebd6`) reading paper.
- **Reading Progress:** Tracks started and completed stories in `localStorage`, displays a progress bar and status badges, and lets students mark stories completed.
- **Bilingual Vocabulary Lists:** Shows key vocabulary terms and definitions in the active language inside the reader view.
- **Live Search:** Filter stories in real time by title, author, summary, or body text in the active language.
- **Warm & White Theme:** Built with a soft cream background (`#fdfbf7`), white cards (`#ffffff`), warm terracotta accents (`#d97736`), and serif typography.
- **Two-File Setup:** All story data lives in `stories.js`, loaded by `index.html` with plain HTML, CSS, and JavaScript.

## Repository Structure

```text
dualleaf/
├── index.html   # Layout, styling, language toggle, search, comfort controls, progress, and reader view
├── stories.js   # Bilingual story entries and vocabulary lists (DUALLEAF_STORIES array)
└── README.md    # Project documentation
