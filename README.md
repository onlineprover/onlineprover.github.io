Online Prover Project Website
=============================

## Local Build



1. [Install Ruby, Jekyll and Bundler](https://jekyllrb.com/docs/installation/)

   On macOS with Homebrew:

        brew install ruby@3.3
        export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
        gem install bundler -v 2.4.19

   Run the `export` command in each new terminal before the commands below.

2. Clone the repository:

        git clone git@github.com:onlineprover/onlineprover.github.io.git
        cd onlineprover.github.io

3. Install dependencies:

        bundle install

4. Run local server:

        bundle exec jekyll serve --livereload

See also [the official GitHub Pages documentation](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll).

## Customization

The site uses [Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/). The customization is covered in the [documentation of the theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/).


## Multilingual Support

The site uses [Polyglot](https://github.com/untra/polyglot). Polyglot is an open-source internationalization plugin for Jekyll.

