1. Execute `bundle update` that will update `Gemfile.lock`
2. Modify `_config.yml` in order to add `vendor` in the `exclude` list
3. `bundle install --path vendor/bundle` # or bundle install only if it has already been executed before
4. `bundle exec jekyll serve -H 0.0.0.0 --trace --watch --force_polling --livereload --livereload-port 4001`

In your browser go to http://localhost:4000/ods-jekyll-theme/sample.html