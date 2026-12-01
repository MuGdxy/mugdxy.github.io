# mugdxy.github.io

Personal academic website of Xinyu Lu, served at <https://mugdxy.github.io>.

Built with Jekyll from the [AcademicPages](https://github.com/academicpages/academicpages.github.io) template.

- Publications: one Markdown file per paper in `_publications/` (category `journals`, `conferences` or `preprints`)
- Talks: one Markdown file per talk in `_talks/`
- Sidebar and site settings: `_config.yml`; header links: `_data/navigation.yml`; home page: `_pages/about.md`

Preview locally with Docker:

```sh
docker run --rm -it -p 4000:4000 -v "$PWD":/srv/jekyll -w /srv/jekyll ruby:3.2 \
  sh -c "gem install bundler:2.3.26 && bundle install && bundle exec jekyll serve --host 0.0.0.0"
```
