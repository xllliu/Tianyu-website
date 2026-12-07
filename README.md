# Tianyu Liu — personal website

A plain static site: five HTML files and one stylesheet. No build step, no
dependencies. Modelled on <https://hemant-tyagi.github.io/>.

## Files

| File | Contents |
| --- | --- |
| `index.html` | Homepage: photo, affiliation, links, research interests, summary |
| `bio.html` | Biography — positions and degrees |
| `publications.html` | Preprints and journal publications |
| `teaching.html` | Teaching and tutoring |
| `talks.html` | Conference presentations |
| `style.css` | All styling for every page |
| `pics/portrait.jpg` | Your photo |
| `links` in each page | `href="bio.html"` etc. — always relative, never absolute |

## Editing

Open any `.html` file in a text editor. The text between tags is what shows on
the page; the `<a href="...">...</a>` parts are links.

- To add a publication, copy one `<li>...</li>` block in `publications.html`
  and edit it. Keep the pattern `Authors, <a href="URL">Title</a>, Venue, Year`.
- To change the photo, replace `pics/portrait.jpg` with another image of the
  same name (roughly 320×330 px, portrait).
- To change colours, edit `style.css`. Headings use `#527bbd`, links `#224b8d`.

## Previewing locally

Open `index.html` in a browser — that's all. Or serve the folder:

```
python -m http.server 8000
```

then visit <http://127.0.0.1:8000/>.

## Publishing

```
git add -A
git commit -m "Update website"
git push
```

One-time setup: in the repository's **Settings → Pages**, set **Source** to
**Deploy from a branch**, branch **main**, folder **/ (root)**.

The site then lives at <https://xllliu.github.io/Tianyu-website/>. All links are
relative, so it works unchanged under that subpath.

## Notes

- There is no Supervision or Organization page, per request.
- Your C.V. PDF is not published (it contains your home address and phone
  number). Only the professional email is on the site.
- The footer credit can be removed by deleting the `<div id="footer">` block
  from each page.
