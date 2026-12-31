## Usage

Template for a Docusaurus documentation site with a blog, published on GitHub Pages.

## Structure

```
docusaurus
├── .github
│   └── workflows
│       ├── ci-publish.yml
│       └── ci-lockfile.yml
├── blog
├── docs
├── src
│   ├── css
│   ├── data
│   ├── pages
│   └── theme
├── static
├── docusaurus.config.js
├── footer.js
├── sidebars.js
├── package.json
└── package-lock.json
```

- **ci-publish.yml** - builds the site on every change to `main` and publishes it to the `gh-pages` branch.
- **ci-lockfile.yml** - makes `package-lock.json` when it is missing; run it by hand from the Actions tab, once.
- **blog** - one file per post, named by its date.
- **docs** - the pages; each folder is a section of the sidebar.
- **css** - the look: `theme.css` for the whole site, `landing.css` for the front page, `blog.css` for the blog.
- **data** - the Updates list shown on the front page.
- **pages** - the front page; delete it with `blog` and `data` for a site of pages only.
- **docusaurus.config.js** - site settings; the title and address come from the repository's name by themselves.
- **package-lock.json** - needed by the build: without it publishing fails.

## Pages

```
Settings
├── Pages
└── Actions > General
```

- **Pages** - set Deploy from a branch to `gh-pages`, or nothing shows.
- **Actions > General** - set Workflow permissions to Read and write, or the publish is refused.

## References

- [Usage guide](https://therepos.github.io/docusaurus/about)

## Resources

- [Docusaurus](https://docusaurus.io/docs)
