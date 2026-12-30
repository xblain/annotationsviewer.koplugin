# Annotations Viewer (All Notes & Highlights) Plugin for KOReader

This plugin scans KOReader's stored annotations (highlights, notes and bookmarks) and provides a single unified interface to browse, filter and manage them across all books you've read.

Key behaviors:
- Aggregates highlights, notes and page bookmarks from KOReader
- Shows book title, date, chapter, highlighted text and any user note for each annotation
- Lets you open the source book at the annotated location
- Edit or delete annotations, change highlight style or color
- Extensive annotations filtering system enabling filtering by highlight color, style, books, collections, authors, series, language, tags, chapters, words in highlights and notes using inclusion and exclusion
- Save a filter and bring it back with one tap
- Export to Markdown or plain text
- Caching annotations for faster loading
- Configure fonts, margins, spacing, truncation length and many more display options from the plugin Settings menu for lots of customization

## Features

- Unified view of all annotations across books
- Bookmarks tab with your page bookmarks and their notes
- Pagination for long annotation lists, with swipes, page keys or Prev / Next buttons
- Chapter headings in the list, styled like the book title
- Filter by highlight color, style (underline/strikeout/invert/lighten), books, KOReader collections, authors, series, language, tags, chapters, highlight text and note text using inclusions and/or exclusions
- Saved filters, shown as chips in Filter & sort
- Sort in up to three steps: date, last edited, last opened book, author, book, filename or place in the book. A single book sorts by date, last edited, position or chapter. All annotations and a single book keep their own sort
- Search matches are underlined in highlights and notes
- Edit note text in-place and save back to the book's settings
- Change highlight style and color and save back to book settings
- Delete annotations
- Go to the highlighted location in the reader. The list opens where you were when you come back
- Export page with a preview: Markdown or plain text, what to include, one file or one per book, or copy to the clipboard
- Annotations button in a book's long-press menu, and gestures for Annotations and Annotations: Bookmarks
- Follows KOReader's language, Chinese (Simplified and Traditional) included. More languages can be added as a .po file in the `locale` folder
- Works in portrait and landscape, the list redraws when you rotate. Landscape width is a setting
- Night mode keeps the real highlight colors
- Chinese, Japanese and Korean text wraps correctly
- Choose how many lines a note shows before it ends with "...", tap it to read all
- Line spacing (also negative), and a separate font, size, space above and indent for notes
- Own font and size for the author name, and capitals or as written for titles, the chapter / date line and the author
- Scrollbar marks follow the sort order: books, authors, months or chapters
- Menus and dropdowns pass gestures you don't use on to KOReader
- Everything scales with your screen DPI
- Customize fonts, margins, spacing, truncation and many other options

## Usage

1. Open KOReader.
2. From the file cabinet menu or within a book select `Annotations`.
3. Browse the list of annotations. Tap an item to view details and access actions:
   - Open book at annotation
   - Edit note text
   - Change highlight style or color
   - Delete annotation

Use the plugin Settings (accessible from the plugin menu) to adjust fonts, font sizes, margins, spacing and other display preferences. Text and spacing have their own page with a preview on top.

## Screenshots

| All annotations | Annotation details | One book, by chapter |
|:---:|:---:|:---:|
| ![All annotations](Screenshots/all-annotations.png) | ![Annotation details](Screenshots/annotation-details.png) | ![One book, by chapter](Screenshots/single-book.png) |

| Bookmarks | Filter | Search |
|:---:|:---:|:---:|
| ![Bookmarks](Screenshots/bookmarks.png) | ![Filter](Screenshots/filter.png) | ![Search](Screenshots/search.png) |

| Sort | Export | Text settings with preview |
|:---:|:---:|:---:|
| ![Sort](Screenshots/sort.png) | ![Export](Screenshots/export.png) | ![Text settings with preview](Screenshots/text-settings.png) |
