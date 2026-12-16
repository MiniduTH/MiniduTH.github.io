# Project pages

Public pages for my projects, served by GitHub Pages at https://miniduth.github.io/.

## Layout

One folder per project, with one folder per page inside it:

```
index.html              list of all projects
nearing/
  index.html            Nearing's page list
  privacy/index.html    https://miniduth.github.io/nearing/privacy/
```

To add a page for another project, make `<project>/<page>/index.html`, then add a link to it in the root `index.html`.

`.nojekyll` tells GitHub Pages to serve the files as they are.
