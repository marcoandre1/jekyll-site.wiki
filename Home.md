Welcome to the jekyll-site wiki!

## [A Simple Bundler Workflow](https://bundler.io/rationale.html#a-simple-bundler-workflow)
- When you first create a Rails application, it already comes with a `Gemfile`. For another kind of application (such as Sinatra), run:
```console
$ bundle init
```
The `bundle init` command creates a simple `Gemfile` which you can edit.
- Next, add any gems that your application depends on. If you care which version of a particular gem that you need, be sure to include an appropriate version restriction:
```console
source 'https://rubygems.org'

gem 'sinatra', '~> 1.3.6'
gem 'rack-cache'
gem 'rack-bug'
```
- If you don't have the gems installed in your system yet, run:
```console
$ bundle install
```
- To update a gem's version requirements, first modify the Gemfile:
```console
source 'https://rubygems.org'

gem 'sinatra', '~> 1.4.5'
gem 'rack-cache'
gem 'rack-bug'
```
and then run:
```console
$ bundle install
```
If `bundle install` reports a conflict between your `Gemfile` and `Gemfile.lock`, run:
```console
$ bundle update sinatra
```
This will update just the Sinatra gem, as well as any of its dependencies.
- To update all of the gems in your Gemfile to the latest possible versions, run:
```console
$ bundle update
```
- Whenever your `Gemfile.lock` changes, always check it in to version control. It keeps a history of the exact versions of all third-party code that you used to successfully run your application.
- When deploying your code to a staging or production server, first run your tests (or boot your local development server), make sure you have checked in your `Gemfile.lock` to version control. On the remote server, run:
```console
$ bundle install --deployment
```
