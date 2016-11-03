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

**Difficulty Level:**

### write a blog about your code in experience on rubygems.org

**Description:** Our community would love to know about your adventures on rubygems.org. You can write about the tasks you fixed, things you learned in the process and your future plans. [Here](https://medium.com/@sonalkr132/rubygems-org-and-me-c38bf64b5ac9#.i5b9a7mu8) is one of our gsoc students talking about how he is going to change the world with metadata migration :bowtie:

**Prerequisites:** You have fixed at least one othertask.

**Difficulty Level:** easy

### A video tutorial explaining our self help changes

**Description:** [rubygems.org has been pushing towards easier and less delayed help support](http://blog.rubygems.org/2016/05/20/rubygems-org-2016-push.html). We have already finalized one of our self help features. You will need to read PR [#1301](https://github.com/rubygems/rubygems.org/pull/1301). Make a video explaining our users how they can delete their user account and what will it do to their gems.

**Prerequisites:** ruby, rails

**Difficulty Level:** easy

### Research about css compressors #1469

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Correct name argument of statsd_count_success method #1480

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Solve n+1 in Api::V1::VersionsController#show #1450

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Come up with advantages and suggested used of double or single quotations

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Implement rubygems AMS

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Implement version and dependency AMS

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Implement web_hook AMS

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Link to a change log from gem page #578

**Description:**
**Prerequisites:**
**Difficulty Level:**
### Integrate comments in rubygems blog

**Description:**
**Prerequisites:**
**Difficulty Level:**
### IRC bot integration for slack

**Description:**
**Prerequisites:**
**Difficulty Level:**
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

**Description:**
**Prerequisites:**
**Difficulty Level:**

### Create an issue on rubygems.org which gets accepted

**Description:**
**Prerequisites:**
**Difficulty Level:**