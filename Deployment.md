Deploying the site is fun!

# Checklist

1. Make sure [the build](http://travis-ci.org/#!/rubygems/gemcutter) is passing: ![passing!?](https://secure.travis-ci.org/rubygems/gemcutter.png?branch=master)
2. Push to staging: `git push origin master:staging`
3. Deploy to staging: `cap staging deploy`. Make sure you have capistrano-ext installed.
4. Verify that the site is alive (http://staging.rubygems.org)
5. Verify any changes you made. If you changed the indexer or how gems are pushed, push one and make sure it gets built. This could be *any* gem, just quickly make one and push it up! (See the next section)
6. Push to production: `git push origin master:production`
7. Deploy to production: `cap production deploy`
8. Grab a beer!

## Pushing a gem to staging

This should work, but doesn't in RubyGems 1.8.x :(

```
gem build some.gemspec
gem push some-1.0.0.gem --host http://staging.rubygems.org
gem list some --clear-sources -raVs http://staging.rubygems.org
```