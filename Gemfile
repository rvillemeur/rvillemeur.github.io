source "https://rubygems.org"

# The site is built by GitHub Pages (classic build, no custom workflow), so we
# pin the same gem set locally. Run `bundle update github-pages` to follow
# GitHub's versions, then `bundle exec jekyll serve`.
gem "github-pages", group: :jekyll_plugins

group :jekyll_plugins do
  # jekyll-feed, jekyll-seo-tag and jekyll-paginate come with github-pages.
  gem "jekyll-compose" # local authoring helper only, not used by GitHub Pages
end

# Needed by `jekyll serve` on Ruby 3.0+.
gem "webrick", "~> 1.8"

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]
