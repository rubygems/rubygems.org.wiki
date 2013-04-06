# Proposal for new RubyGems index format
We all know that current implementation of RubyGems indexes sucks. It's doesn't contain dependency information and requires ALOT of efforts in order to build list of dependencies and slow downs installations/updates of gems. This affecting bundler as well and causes bugs like [these](https://github.com/carlhuda/bundler/issues/2277)

### Planned Features
1. **Incremental updates**: currently, index every 5 minutes. so, rubygems's client should only download what's changed.
2. **Faster Dependency Resolution**: current index format doesn't contain dependency information & requires LOT of calls over network which is slow. New index format should contain all required dependency information so that rubygem client can resolve dependency on its own without making a call over network.
3. **Provide Incremental feed of yank**s: `bundler-api` needs an incremental feed of yanks, as well as new specs.
4. **Easy Mirror Setup**: In Wake of recent exploits, We want to avoid Single point of failure(SPOF) which means setting up mirrors should be made as easy-as-possible. This also means moving away from  deeply coupled formats like Marshal as it would enables non-ruby mirrors, which is good over a long term view, particularly for cross-system assurance
5. Should be faster overall
6. Anything else?

### Proposals
1. [Unified Index Format](https://github.com/rubygems/rubygems/issues/454) by @y8: , see [comment](https://github.com/rubygems/rubygems/issues/454#issuecomment-15639791) & [this gist](https://gist.github.com/y8/26650196c1ceaeb52cb7) to know about the proposal
2. 


### Todo List
1. Document RubyGems internals & provide spec for writing rubygems server.
2. what else?


### Ideas/Comments/Suggestion
If you have any Ideas/Comments/Suggestions or any other feedback, add that below
1. Reduce reliance on server, make the rubygem client smarter. It would help to enable better offline support which is needed when  travelling or in places where network connectivity is bad or absent 
1. what else?
