1. Execute `bundle update` that will update `Gemfile.lock`
1. Run `bundle config set --local path 'vendor/bundle'` # if hasn't already been executed before
1. `bundle install`
1. `bundle exec jekyll serve -H 0.0.0.0 --trace --watch --force_polling --livereload --livereload-port 4001`

In your browser go to http://localhost:4000/ods-jekyll-theme/sample.html