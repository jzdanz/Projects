# Projects
A place to put all my college design projects.

This is the source of my portfolio site, built by GitHub Pages.

## Add a project
1. Put its images in `assets/images/`.
2. Copy a file in `_projects/`, rename it (the file name becomes the web address), and fill it in.
3. Delete the `sample: true` line. `order` sets its place on the home page; the lowest number is the large one at the top.

Name, intro, about text and links are in `_config.yml`. Links left as `""` are hidden.

## Preview on your computer
`gem install jekyll webrick`, then `jekyll serve`, and open http://localhost:4000/Projects/
