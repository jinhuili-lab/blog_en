source "https://rubygems.org"

gem "jekyll", "~> 4.4"
gem "minima", "2.5.2"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-seo-tag", "~> 2.8"
  gem "jekyll-sitemap", "~> 1.4"
end

# Windows / JRuby compatibility (harmless on Linux CI)
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

platforms :jruby do
  gem "webrick"
end