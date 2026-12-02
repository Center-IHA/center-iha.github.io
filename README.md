# center-iha.github.io

Website of the Center for Intelligence and Human Affairs, built with Jekyll and
hosted on GitHub Pages at https://center-iha.github.io. Every change committed to
the default branch goes live automatically in about a minute.

## How to update the site

Routine updates are made in plain-text files; you rarely need to touch HTML or CSS.
The easiest way is on GitHub: open the file, click the pencil icon, edit, and click
**Commit changes**.

| I want to… | Edit this file | What to do |
|---|---|---|
| Add a **project** | `_projects/` | Copy an existing `.md` file and rename it (the name becomes the address `/projects/<name>/`). Add a matching kolam at `assets/kolams/<name>.svg`. It appears on the home and Research pages. |
| Add a **paper, preprint or artifact** | `_data/publications.yml` | Follow the example in the file. Only list outputs that actually exist. |
| Add a **blog post / op-ed** | `_data/blog.yml` | Add a new entry at the top. |
| Add or edit a **person** | `_data/people.yml` | Copy an existing entry. The first person listed gets a row of their own. Photos go in `assets/people/`. |
| Change the **email, tagline, navigation, copyright or member log-in** | `_data/settings.yml` | Edit the labelled settings. |
| Edit **Contact**, **Members** or **home** text | `contact.html`, `members.html`, `index.html` | Edit the paragraphs between the tags. |
| Edit **Support the Center** | `_includes/support.html` | Edit the paragraphs. |

Every data file starts with a comment block explaining each field.

Note: op-eds are also listed on Vish Karthikeyan's personal site
(`vish-karthikeyan.github.io`, `_data/writing.yml`). Add new pieces to both.

## Where things are

```
_config.yml            site address and project pages
_data/                 settings, people, publications, blog
_projects/             one file per project
index.html, research.html, blog.html, people.html,
contact.html, members.html, 404.html
_layouts/              default (every page) and project
_includes/             header, footer, logo mark, project kolam, support section
assets/css/site.css    all styling
assets/fonts/          self-hosted Hanken Grotesk and Newsreader (see FONTS.txt)
assets/logo/           logo files, favicon, social preview image
assets/kolams/         project identifiers and the home-page kolam
assets/people/         photos
```

## Previewing locally (optional)

Requires Ruby. From this folder: `bundle install`, then `bundle exec jekyll serve`,
and open http://localhost:4000.
