**THIS PAGE IS A WORK IN PROGESS** :warning: :construction:

## Statistics dashboard for Bundler, Ruby, and Rubygems versions

**Description:** Read issue [#1335](https://github.com/rubygems/rubygems.org/issues/1335) and get yourself familiar other existing implementations[1][2]. Take a look at PR [#1390](https://github.com/rubygems/rubygems.org/pull/1390). [We had a dashboard](https://metrics.librato.com/s/public/mv0aetg14?duration=86400&intercom=false), however it stopped working when we [migrated bundler-api into rubygems.org](https://github.com/rubygems/rubygems.org/pull/1225).


[1] http://sparkle.psionides.eu/feeds/gitifier/statistics

[2] http://blog.cocoapods.org/Stats/

**Prerequisites:** ruby, rails, stasd

**Difficulty Level:** Epic

**Categories:** Code, Research

### Implement Analytics class in bundler

**Description:** As of now analytics about gem usage is collected by [user_agent](https://github.com/bundler/bundler/blob/master/lib/bundler/fetcher.rb#L166-L199). It is too long and complicated. The functionality needs to be extracted into an object. Checkout [Replace Method with Method Object](http://refactoring.com/catalog/replaceMethodWithMethodObject.html).

**Prerequisites:** ruby, bundler

**Difficulty Level:** Medium

**Categories:** Code, Refactoring

### Improve code climate score

**Description:** Our [codeclimate](https://codeclimate.com/github/rubygems/rubygems.org) score is 3.21 GPA. We will mark this complete after you have solved at least three complain from codeclimate. [SearchesHelper](https://codeclimate.com/github/rubygems/rubygems.org/SearchesHelper) seems like an easy place to start. Click the :book: icon on the suggestion page to read further.

**Prerequisites:** ruby, rails

**Difficulty Level:** medium

**Categories:** refactoring, quality assurance

### write a blog about your code in experience on rubygems.org

**Description:** Our community would love to know about your adventures on rubygems.org. You can write about the tasks you fixed, things you learned in the process and your future plans. [Here](https://medium.com/@sonalkr132/rubygems-org-and-me-c38bf64b5ac9#.i5b9a7mu8) is one of our gsoc students talking about how he is going to change the world with metadata migration :bowtie:

**Prerequisites:** You have fixed at least one othertask.

**Difficulty Level:** easy

**Categories:** Outreach

### A video tutorial explaining our self help changes

**Description:** [rubygems.org has been pushing towards easier and less delayed help support](http://blog.rubygems.org/2016/05/20/rubygems-org-2016-push.html). We have already finalized one of our self help features. You will need to read PR [#1301](https://github.com/rubygems/rubygems.org/pull/1301). Make a video explaining our users how they can delete their user account and what will it do to their gems.

**Prerequisites:** ruby, rails

**Difficulty Level:** easy

**Categories:** Outreach

### Research about css compressors

**Description:** Read PR [#1469](https://github.com/rubygems/rubygems.org/pull/1469). Find out what other options we have and which one would be best suited for rubygems.org 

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

**Description:** Read Issue [#1450](https://github.com/rubygems/rubygems.org/issues/1450) and checkout discussion [here](https://github.com/rubygems/rubygems.org/commit/66765d45a4472fb458bf9fa47a83f092941a5016#commitcomment-19480753). Checkout [this blog](https://www.sitepoint.com/silver-bullet-n1-problem/) to better n+1 problem.

**Prerequisites:** rails, SQL

**Difficulty Level:** Epic

**Categories:** Code, Research

### Come up with advantages/disadvantages double or single quotations and fix inconsistency of their usage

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

### Link to a change log from gem page 

**Description:** We want to encourage rubygems users to maintain a changelog of their gem. You can read details about it on issue [#578](https://github.com/rubygems/rubygems.org/issues/578). PR [#728](https://github.com/rubygems/rubygems.org/pull/728) implementation is very old, however feel free to get the general feel of the feature from the PR. Checkout http://keepachangelog.com/

**Prerequisites:** rails, rubygems

**Difficulty Level:** Medium

**Categories:** Code

### Integrate comments on rubygems blog

**Description:** We blog at http://blog.rubygems.org/. We would like to explore community our option of adding a comment section to our blogs so that our users can share their views recent development on rubygems. Open an issue on https://github.com/rubygems/rubygems.github.com with your planned implementation before you open any PR. Checkout [disqus](https://disqus.com/)

**Prerequisites:** Ruby

**Difficulty Level:** Medium

**Categories:** Research, Code

### IRC bot integration for slack

**Description:** We are #rubygems on Freenode. Most of our team members hangout in [on slack](https://bundler.slack.com/). We want to integrate an IRC bot into rubygem.org-events channel which would let us know if anyone reaches us on freenode. Checkout: [slack-irc](https://github.com/ekmartin/slack-irc)

**Prerequisites:** slack

**Difficulty Level:** medium

**Categories:** Code

### Introduce code coverage

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Increase overall code coverage by more than 2 percent

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Research about how to expire user page from cache when user session ends

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Find out if other authentication libraries are vulnerable to script_name or token leak

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Get thoughtbot/clearance#715 fixed and remove the override in rubygems.org

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Set up your development environment and send us some interesting data we don't know about rubygems

**Description:**
**Prerequisites:**
**Difficulty Level:**
### web_hook refactoring #1434

**Description:** [Our webhook](http://guides.rubygems.org/rubygems-org-api/#webhook-methods) failure rate is unreasonably high (3 failures : 1 success). Checkout issue [#1434](https://github.com/rubygems/rubygems.org/issues/1434). web_hooks table already has a counter for failure. We expect that web_hook is disabled when failure counter has reached a threashold. `/api/v1/web_hooks/fire` will reable the disabled web_hook.

**Prerequisites:** rails, webhooks

**Difficulty Level:** easy

**Categories:** Code

### Opem issues on rubygems.org which gets accepted

**Description:** We would love to know your idea on how we can make rubygems.org better. You can either file a bug report, suggest improvement in an existing feature or suggest a new one. At least one rubygems team member of show support for your issue. We will mark this task complete after you have opened 3 such issues. Get familiar with rubygems ecosystem at guides.rubygems.org

**Prerequisites:** rails, rubygems

**Difficulty Level:** medium

**Categories:** Outreach