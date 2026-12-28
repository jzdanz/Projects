# Projects
A place to put all my college design projects.

This is the source of my portfolio site, built by GitHub Pages.

## Add a project
1. Put its images in `assets/images/`. For a sharper view when someone clicks an image, also put a larger copy with the same name in `assets/images/large/`.
2. Copy a file in `_projects/`, rename it (the file name becomes the web address), and fill it in.
3. `order` sets its place on the home page, lowest first. `wide: true` gives it the full width. Without a `cover`, the title is shown in its place.

Name, intro, about text and links are in `_config.yml`. Links left as `""` are hidden.

## Preview on your computer
`gem install jekyll webrick`, then `jekyll serve`, and open http://localhost:4000/Projects/
