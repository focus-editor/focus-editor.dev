# focus-editor.dev

The site uses GitHub Pages' built-in Jekyll build. In **Settings → Pages**, use **Deploy from a branch** with `main` and `/(root)`. No generated files need to be committed.

Edit `index.html` for the home page and `docs.html` for documentation. The shared page shell and main navigation are in `_layouts/default.html`. Reusable markup is in `_includes/`.

To preview locally, install Ruby and Bundler (on Windows, use RubyInstaller with Devkit), then run:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/` for the home page or `http://localhost:4000/docs.html` for documentation.