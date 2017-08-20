## Acceptance Testing with RSpec, Capybara, and Selenium

Technologies used to test the site:
* [RSpec](http://rspec.info/) - Behaviour Driven Development for Ruby
* [Capybara](https://github.com/jnicklas/capybara) - Simulates user interaction
* [Selenium](http://www.seleniumhq.org/) - Automates browsers
* [rack-jekyll](https://github.com/adaoraul/rack-jekyll) - Serves the site

Tests are written in RSpec with Capybara as the acceptance test API Selenium automates the browser to run these tests against the site which is served by rack-jekyll.

References:
* https://gist.github.com/deanmarano/aeae5cd2d357fec1b06e30ead397d4e3