RubyGems.org (the application) uses a bunch of Ruby gems - just like any other Rails app. However, we must vendor all our required gems so that we don't need RubyGems.org to run RubyGems.org. As you can imagine, we could back ourselves into a corner if the service was down and we couldn't deploy the service.

To solve this, we store every .gem we need in a [separate repository](https://github.com/rubygems/rubygems.org-vendor). See [this blog post](http://blog.rubygems.org/2015/02/01/rewriting-history.html) for details about this separate repository.

To update any gems in our bundle, we must follow specific steps. This should only be done by core team members with write access to the repository. Contributors may ignore these steps for local development.

## One time repository setup

From the main rubygems.org repository:

1. Run `git submodule init`
2. Run `git submodule update`

This will setup the git submodule and pull down the vendor repo.

## Steps to add/update a gem
1. Update the `Gemfile` and run `bundle install` or `bundle update` as usual.
2. Run tests, to ensure everything is working properly.
3. Run `bin/update_vendor_cache`. This will run all the steps to save the updated .gem files including pushing the vendor repo to GitHub.
4. You will be left with a local git change to the submodule. You will need to commit this (by itself or with other changes) to the main repo and push to GitHub.

NOTE: Since we only use the master branch of the vendor repo, these steps should only be done when we are ready for them to be on master of the main repo.