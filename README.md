# junaayd123.github.io

## Editing the About text

Edit `_includes/about.md`. The first paragraph is shown larger, as the intro.

## Writing a new blog post

1. Make a file in `_posts/` named `YYYY-MM-DD-some-title.md`, for example `_posts/2026-12-01-my-robot.md`.
2. Put this in it:

   ```markdown
   ---
   title: My Robot
   ---

   Write here. Leave a blank line between paragraphs.

   ## A smaller heading

   **bold**, *italic*, [a link](https://example.com), `code`

   - a list
   - of things

   ![description of the picture](/images/robot.jpg)
   ```

3. Commit and push. GitHub Pages builds the site, and the post shows up on the homepage, newest first.

Notes:

- The date comes from the filename. Posts dated in the future stay hidden until a build on or after that date.
- The `---` lines and the `title:` are required. If the title contains a colon, wrap it in quotes.
- For pictures, put the file in an `images/` folder.

## Previewing on your computer (optional)

Opening `index.html` directly no longer shows the posts, because Jekyll has to build the page first.

Install once:

```sh
gem install jekyll:3.10.0 kramdown-parser-gfm webrick csv base64 bigdecimal logger
```

Then, from this folder:

```sh
"$(gem environment gemdir)/bin/jekyll" serve
```

Open http://localhost:4000. Press `Ctrl+C` to stop.

## Themes

The themes (Default, Hero, Aqua and Metro) all live in `index.html`.
