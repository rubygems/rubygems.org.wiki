Deploying the site is fun!

# Checklist

1. Make sure [the build](http://travis-ci.org/#!/rubygems/gemcutter) is passing: ![passing!?](https://secure.travis-ci.org/rubygems/gemcutter.png?branch=master)
2. Push to staging.
3. Deploy to staging.
4. Verify that the site is alive (http://staging.rubygems.org)
5. Verify any changes you made. If you changed the indexer or how gems are pushed, push one and make sure it gets built. This could be *any* gem, just quickly make one and push it up! (See the next section)
6. Push to master.
7. Deploy to production.
8. Grab a beer!

**For deploy instructions, see the infrastructure wiki page: https://github.com/rubygems/rubygems-infrastructure/wiki/Deploying-the-application**

## Pushing a gem to staging

```
gem build some.gemspec
gem push some-1.0.0.gem --host https://staging.rubygems.org
gem list some --clear-sources -raVs https://staging.rubygems.org
```