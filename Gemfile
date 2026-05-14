source "https://rubygems.org"

# Use the github-pages gem to match what GitHub Pages builds with.
# Pin: https://pages.github.com/versions/
gem "github-pages", group: :jekyll_plugins

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
end

# Windows / JRuby compatibility
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]

# http_parser.rb needed for Ruby 3+ on some platforms
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
