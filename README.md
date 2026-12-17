# Alexa Thea Deleña | Professional Portfolio

My personal portfolio website, built with [Jekyll](https://jekyllrb.com) and the [techfolios](https://github.com/techfolios/template) template. It shows who I am, the projects I've worked on, and my resume.

**Live site:** [https://Leeexxx367.github.io](https://leeexxx367.github.io/Portfolio/)

## About me

I'm a B.S. Computer Engineering student at LPU Davao (expected graduation 2029), based in Davao City, Philippines. I like building things from the ground up, from configuring networks and working with hardware to hosting and modding game servers.

## What's on the site

- **Home:** a short introduction and my featured projects
- **Projects:** [AlgoLens](projects/algolens.md), an interactive data structures and algorithms visualizer built with Python and Flet (team project)
- **Resume:** skills and education

## Project structure

```
├── _config.yml        # Site title, url and baseurl
├── _data/bio.json     # My details: name, email, skills, education
├── _includes/         # Reusable page parts (about section, project cards)
├── _layouts/          # Page layouts
├── projects/          # One Markdown file per project
├── img/               # Profile picture and project images
├── index.html         # Home page
└── resume.html        # Resume page (generated from bio.json)
```

## Running it locally

Requirements: Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Editing the site

- **Personal details and resume:** edit `_data/bio.json`.
- **Site title and URL:** edit `_config.yml`.
- **Add a project:** copy `projects/algolens.md`, change the front matter (title, date, labels, summary, image) and write the description below it.
- **Images:** replace `img/profile-placeholder.png` and `img/algolens/algolens-square.png`.

## Deployment

The site is hosted with GitHub Pages. Name the repository `<username>.github.io`, push to the default branch, and enable Pages under **Settings → Pages**.

## Credits

Template by [techfolios](https://github.com/techfolios/template), released under its original license (see `LICENSE.md`).

## Contact

alexatheadelena@gmail.com
