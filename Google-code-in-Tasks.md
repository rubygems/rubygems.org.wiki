**THIS PAGE IS A WORK IN PROGESS** :warning: :construction:

## Statistics dashboard for Bundler, Ruby, and Rubygems versions

**Description:** Read issue [#1335](https://github.com/rubygems/rubygems.org/issues/1335) and get yourself familiar with other existing implementations[1][2]. Take a look at PR [#1390](https://github.com/rubygems/rubygems.org/pull/1390). [We had a dashboard](https://metrics.librato.com/s/public/mv0aetg14?duration=86400&intercom=false), however it stopped working when we [migrated bundler-api into rubygems.org](https://github.com/rubygems/rubygems.org/pull/1225).


[1] http://sparkle.psionides.eu/feeds/gitifier/statistics

[2] http://blog.cocoapods.org/Stats/

**Prerequisites:** rails, stasd

**Difficulty Level:** Epic

**Categories:** Code, Research

### Implement Analytics class in bundler

**Description:** As of now analytics about gem usage is collected by [user_agent](https://github.com/bundler/bundler/blob/master/lib/bundler/fetcher.rb#L166-L199). It is too long and complicated. The functionality needs to be extracted into an object. Checkout [Replace Method with Method Object](http://refactoring.com/catalog/replaceMethodWithMethodObject.html).

**Prerequisites:** ruby, bundler

**Difficulty Level:** Medium

**Categories:** Code, Refactoring

### Improve code climate score

**Description:** Our [codeclimate](https://codeclimate.com/github/rubygems/rubygems.org) score is 3.21 GPA. We will mark this complete after you have solved at least three complains from codeclimate. [SearchesHelper](https://codeclimate.com/github/rubygems/rubygems.org/SearchesHelper) seems like an easy place to start. Click the :book: icon on the suggestion page to read further.

**Prerequisites:** ruby, rails

**Difficulty Level:** medium

**Categories:** refactoring, quality assurance

### write a blog about your code in experience on rubygems.org

**Description:** Our community would love to know about your adventures on rubygems.org. You can write about the tasks you finished, things you learned in the process and your future plans. [Here](https://medium.com/@sonalkr132/rubygems-org-and-me-c38bf64b5ac9#.i5b9a7mu8) is one of our gsoc students talking about how he is going to change the world with metadata migration :bowtie:

**Prerequisites:** You have fixed at least one othertask.

**Difficulty Level:** easy

**Categories:** Outreach

### A video tutorial explaining our self help changes

**Description:** [rubygems.org has been pushing towards easier and less delayed help support](http://blog.rubygems.org/2016/05/20/rubygems-org-2016-push.html). We have already finalized one of our self help features. You will need to read PR [#1301](https://github.com/rubygems/rubygems.org/pull/1301). Make a video explaining our users how they can delete their user account and what will it do to their gems.

**Prerequisites:** ruby, rails

**Difficulty Level:** easy

**Categories:** Outreach

### Research about css compressors

**Description:** Read PR [#1469](https://github.com/rubygems/rubygems.org/pull/1469). Find out what other options do we have and which one would be best suited for rubygems.org 

**Prerequisites:** None

**Difficulty Level:** easy

**Categories:** Research

### Correct name argument of statsd_count_success method #1480

**Description:** statsd_count_success method's name argument doesn't need .success suffix. This gets reported as Webhook.perform.success.success and Webhook.perform.success.failure.

You can read relevant doc here:
http://www.rubydoc.info/gems/statsd-instrument/2.0.10/StatsD%2FInstrument%3Astatsd_count_success

**Prerequisites:** ruby

**Difficulty Level:** easy

**Categories:** code

### Solve n+1 in Api::V1::VersionsController#show

**Description:** Read Issue [#1450](https://github.com/rubygems/rubygems.org/issues/1450) and checkout discussion [here](https://github.com/rubygems/rubygems.org/commit/66765d45a4472fb458bf9fa47a83f092941a5016#commitcomment-19480753). Checkout [this blog](https://www.sitepoint.com/silver-bullet-n1-problem/) to better understand n+1 problem.

**Prerequisites:** rails, SQL

**Difficulty Level:** Epic

**Categories:** Code, Research

### Come up with advantages/disadvantages of double or single quotations and fix inconsistency of their usage

**Description:** rubygems.org uses both single quote and double quote strings. [ruby-style-guide](https://github.com/bbatsov/ruby-style-guide) would be good place to start. Once we decide which one do we want to use, we expect that you will fix all the offenses and enable rubocop to check for any further offenses.

**Prerequisites:** rubocop, code style

**Difficulty Level:** easy

**Categories:** quality assurance

### Implement rubygems AMS

**Description:** We tried to introduce [active-model-serializers](https://github.com/rails-api/active_model_serializers) in PR [#1409](https://github.com/rubygems/rubygems.org/pull/1409), however PR got too big. You can checkout what is expected of you in PR [#1464](https://github.com/rubygems/rubygems.org/pull/1464). Checkout [AMS guide](https://github.com/rails-api/active_model_serializers/tree/master/docs).

**Prerequisites:** rails, AMS

**Difficulty Level:** Easy

**Categories:** Code

### Implement version and dependency AMS

**Description:** We tried to introduce [active-model-serializers](https://github.com/rails-api/active_model_serializers) in PR [#1409](https://github.com/rubygems/rubygems.org/pull/1409), however PR got too big. You can checkout what is expected of you in PR [#1464](https://github.com/rubygems/rubygems.org/pull/1464). Checkout [AMS guide](https://github.com/rails-api/active_model_serializers/tree/master/docs).

**Prerequisites:** rails, AMS

**Difficulty Level:** Easy

**Categories:** Code

### Implement web_hook AMS

**Description:** We tried to introduce [active-model-serializers](https://github.com/rails-api/active_model_serializers) in PR [#1409](https://github.com/rubygems/rubygems.org/pull/1409), however PR got too big. You can checkout what is expected of you in PR [#1464](https://github.com/rubygems/rubygems.org/pull/1464). Checkout [AMS guide](https://github.com/rails-api/active_model_serializers/tree/master/docs). Read about [complication with web_hook AMS implementation](https://github.com/rubygems/rubygems.org/pull/1409#r77448047) and ask @bf4 verify your implementation.

**Prerequisites:** rails, AMS

**Difficulty Level:** Medium

**Categories:** Code

### Link to a changelog from gem page 

**Description:** We want to encourage rubygems users to maintain a changelog of their gem. You can read details about it on issue [#578](https://github.com/rubygems/rubygems.org/issues/578). PR [#728](https://github.com/rubygems/rubygems.org/pull/728) implementation is very old, however feel free to get the general feel of the feature from the PR. Checkout http://keepachangelog.com/

**Prerequisites:** rails, rubygems

**Difficulty Level:** Medium

**Categories:** Code

### Integrate comments on rubygems blog

**Description:** We blog at http://blog.rubygems.org/. We would like to explore our option of adding a comment section to our blogs so that our users can share their views towards recent development on rubygems. Open an issue on https://github.com/rubygems/rubygems.github.com with your planned implementation before you open any PR. Checkout [disqus](https://disqus.com/)

**Prerequisites:** Ruby

**Difficulty Level:** Medium

**Categories:** Research, Code

### IRC bot integration for slack

**Description:** We are #rubygems on Freenode. Most of our team members hangout [on slack](https://bundler.slack.com/). We want to integrate an IRC bot into rubygem.org-events channel which would let us know if anyone messages in our channel on freenode. Checkout: [slack-irc](https://github.com/ekmartin/slack-irc)

**Prerequisites:** slack

**Difficulty Level:** medium

**Categories:** Code

### Introduce code coverage

**Description:** [coverall](https://coveralls.io/) is popularly used. Checkout their [rails setup guide](https://coveralls.zendesk.com/hc/en-us/articles/201769485-Ruby-Rails). We would be willing to reconsider our options if you would like to suggest some other service. You would need to set up coverall on your fork of rubygems.org and send us a PR with configration change needed.

**Prerequisites:** coverall, code coverage

**Difficulty Level:** easy

**Categories:** code coverage

### Increase overall code coverage by more than 2 percent

**Description:** We want to improve our code coverage on rubygems.org. Checkout the missed lines from coverall and write tests for them.

**Prerequisites:** minitest, factory_girl_rails, testing

**Difficulty Level:** Medium

**Categories:** code coverage, testing

### Research about how to expire user page from cache when user session ends

**Description:** When user logs out from their session, we expect that their local browser cache gets expired as well. However, this is not how it works at the moment. One can just click back button and see all the cached paged. It may reveal sensitive information like api key.

**Prerequisites:** rails, caching

**Difficulty Level:** Epic

**Categories:** security

### Find out if other authentication libraries are vulnerable to script_name or confirmation token leak

**Description:** Recently we reported a [XSS bug in will_paginate](https://github.com/mislav/will_paginate/commit/ec9b9851901f8b74adc945302c0520320aaa7ead) and [confirmation token leak on clearance](https://robots.thoughtbot.com/is-your-site-leaking-password-reset-links). We want to verify whether other similar libraries are vulnerable to these attacks. libaries to verify: [Kaminari](https://github.com/amatsuda/kaminari), [will_paginate](https://github.com/mislav/will_paginate) with sinatra, [Authlogic](https://github.com/binarylogic/authlogic) and [Devise](https://github.com/plataformatec/devise).

**Prerequisites:** XSS, authentication

**Difficulty Level:** Medium

**Categories:** security

### Get thoughtbot/clearance#715 fixed and remove the override in rubygems.org

**Description:** Checkout PR [#1482](https://github.com/rubygems/rubygems.org/pull/1482). We have reported the bug upstream(thoughtbot/clearance#715). Confirm with clearance authors that this is something that needs fixing and send a PR. Remove the overridden method from rubygems.org once it gets fixed on clearance.

**Prerequisites:** rails, clearance

**Difficulty Level:** medium

**Categories:** code, outreach

### Set up your development environment and send us some interesting data we don't know about rubygems

**Description:** Aja Hammerly gave a really awesome talk at GORUCO 2016, where she explains how she used [rubygems.org data dump](https://rubygems.org/pages/data) to find out intresting facts about gems usage. Checkout [Exploring Big Data with rubygems.org Download Data by Aja Hammerly](https://www.youtube.com/watch?v=0mzNNg62_kM). You are free to use any big data analysis tool, however we are sure than sql queries should enough as well. [Here](https://github.com/rubygems/rubygems.org/blob/master/script/load-pg-dump) is our script to load the data dump in your development environment.

**Prerequisites:** SQL, Big data

**Difficulty Level:** medium

**Categories:** outreach

### Disable failing web_hooks

**Description:** [Our webhook](http://guides.rubygems.org/rubygems-org-api/#webhook-methods) failure rate is unreasonably high (3 failures : 1 success). Checkout issue [#1434](https://github.com/rubygems/rubygems.org/issues/1434). web_hooks table already has a counter for failure. We expect that web_hook is disabled when failure counter has reached a threashold. `/api/v1/web_hooks/fire` will reable the disabled web_hook.

**Prerequisites:** rails, webhooks

**Difficulty Level:** easy

**Categories:** Code

### Open issues on rubygems.org which gets accepted

**Description:** We would love to know your ideas on how we can make rubygems.org better. You can either file a bug report, suggest improvement in an existing feature or suggest a new one. At least one rubygems team member has to show support for your issue. We will mark this task complete after you have opened 3 such issues. You can get familiar with rubygems ecosystem at [guides.rubygems.org](http://guides.rubygems.org/).

**Prerequisites:** rails, rubygems

**Difficulty Level:** medium

**Categories:** Outreach

### Automate updating versions.list file

**Description:** We expect you to write a [rake task](http://railscasts.com/episodes/66-custom-rake-tasks) and [cap task](http://capistranorb.com/documentation/getting-started/tasks/#)
 to automate updation of versions.list file. Checkout issue [#1400](https://github.com/rubygems/rubygems.org/issues/1400) for detailed description.

**Prerequisites:** rake tasks, capistrano tasks

**Difficulty Level:** medium

**Categories:** Code, automation

### Script to migrate issues and PRs from bundler to rubygems

**Description:** We are working on merging rubygems and bundler. checkout [rubygems/rubygems#1681](https://github.com/rubygems/rubygems/issues/1681). We expect you to write a script which will help us migrate issues and PRs from bundler/bundler to rubygems/rubygems. You can talk to @segiddins if you need help.

**Prerequisites:** any scripting langauge, github

**Difficulty Level:** medium

**Categories:** Code