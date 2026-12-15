# Vijay Kuncham's personal website

**Live site: [variiish06.github.io](https://variiish06.github.io)**

My personal homepage. I'm a Computer Science student at RV College of Engineering, Bengaluru, and a cofounder of Namma Mentors. I build backends, payments and LLM agents.

## What's on it

- **Homepage:** a short introduction, contact links and my projects.
- **Project write-ups:** longer pages on [idempotent payments for Namma Mentors](https://variiish06.github.io/projects/payments.html), [an LLM agent pipeline for aerospace news](https://variiish06.github.io/projects/aeronews.html) and [DeliriumWatch](https://variiish06.github.io/projects/deliriumwatch.html).
- **Monthly notes:** what I built and learned each month.
- **Resume:** [open the PDF](https://variiish06.github.io/pdfs/Venkata_Kuncham_Resume.pdf).

## How it's built

Plain HTML with Bootstrap 4 from a CDN and one stylesheet, served by GitHub Pages. There is no build step and no JavaScript: every commit to `main` goes live in a minute or two.

```
index.html          homepage
projects/           project write-ups
notes/              monthly notes
css/styles.css      styles
imgs/profile.jpg    profile photo (hidden on the site for now)
pdfs/               resume
```

To run it locally, clone the repo and open `index.html` in a browser.

## Editing

How I update the site (monthly notes, new projects, a new resume) is in [EDITING.md](EDITING.md).
