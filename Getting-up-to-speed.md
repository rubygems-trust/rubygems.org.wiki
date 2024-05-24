# Getting up to speed.
This page should give you a general understanding of the issue under discussion and helps to organize discussions into systematic groups by general categories. The goal is to help new team members easily catch up with progress without mining thru all long discussions. Every individual is welcome to contribute into specific area of the solution by participating in existing or creating new discussion. Here discussions are kept as topics in [issues list](https://github.com/rubygems-trust/rubygems.org/issues) and in the [**#rubygems-trust** IRC channel on Freenode](http://irclog.whitequark.org/rubygems-trust) for those moments when we need interactive communication.

Please, stay focus, keep every discussion to specific issue and do not try to state a whole solution in a single discussion thread. The problem is too complex to get over it in one jump.

## The Problem.
Ruby world has been enjoying a true freedom of software and true sharing of code by running Rubygems.org package repository. In the early days, security concerns were not a priority, and the current approach allows you to automatically install code and its dependencies without any validation of code authenticity. Most of the packages are maintained on a volunteer basis and do not have constant monitoring or independent code review. If an attacker gets access to Rubygems.org and alters code hosted in the repository, that can easily go undetected by you. This allows an attacker to silently gain full access over your credentials at "legitimate" installation / update time. (If the magnitude of this gem code authentication problem is still not clear to you, just [watch Ben Smith’s presentation](http://www.youtube.com/watch?v=z-5bO0Q1J9s), then google "Rubygems.org security been compromised" to find more in-depth explanations.

**Facts:**
* Rubygems.org repository keeps duplication copy of release version of code usually available in external development repository.
* This public repository is huge and runs under volunteer support. Any solution should keep this limitation in mind.
* Ruby community is very diverse and decentralized. Lets keep the freedom. No pushing.
* Installing gem from public repository without ability to authenticate code is simple not acceptable for significant part of ruby community.
* Authentication must be supported on many Ruby implementations / platforms. MRI, Jruby, Ruby on windows.

## What is a reasonable code authentication solution?
Ruby community needs to find one solution (ideally) that suites vast diversity of users. Therefore  any productive discussion on solution must consider interest of all major user groups. 

Categories of ruby users (use cases):
* Business user.
* Relaxed developer. 
* Concerned developer.

### Business user use case.
Company runs business on Ruby on Rails (RoR) and needs to install hundreds of packages into production. No fun. It is willing to do extra steps and/or $ to make sure only authenticated code is installed in production. 

###  Relaxed developer use case.
Usually a freelancer or “for fun” coder. Do not share concern of a need for rock solid authentication. However would not mind to have easy to use tool for free. Fun is all. Do not want to spend $ or make significant efforts (like those procedures with centralized certificate authorities). Needs one click installation tool for gem and freedom to publish hist own gem on Rubygems.org.

###  Concerned developer use case.
It may do coding as business or simply have other reasons to care about his development box and wish to install code only after package been authenticated. Willing to get compromise on level of code authentication on per installation base (~user/.rvm/). More demanding level at clients network in test environments. Base authentication on private development box to try gems or newer versions that may be not part of authentication level required by client.

## Out of scope issues.
* What implementation of signature algorithm to use.
* How to force code validation and other security improvements required in gem installation process.

These topics are very important however not directly affect choice of solution. An exact choice needs to be done at implementation step. Please do not confuse discussion on general approach to solution and   implementation mechanism. If you feel a rush to jump into implementation details discussion, please create separate pages on wiki to track progress of your discussions and stay productive in separate issues thread. Do not mix implementation details into general discussions for mutual benefits.

## Proposed solutions.
Following pages are for tracking discussion progress in each category. Expected on each page: brief description of specific solution, a short summary of pros and cons with consideration of each ruby user use cases, list of important discussion issues for user to participate and come to consensus.

* Gem is self signed by gem maintainer. [SS solution](self_signed_solution).
* Centralized Certificate Authority and chain of trust. [CA solution](CA_solution).
* Web of trust. [WOT solution](WOT_solution).
* Double independent signatures. [DS solution](Double-Signature-solution).

## Conclusion.
We need to come into agreement on changes required to Rubygems.org and gem installation binaries.
At this time every proposed solution is under discussion and collects its pros and cons. It is not obvious which one is best for all ruby users. How to make a decision would be a challenge later on. Now we need to get complex understanding of pros and cons for each proposal. There is a chance to have some mixed in solution as compromise giving free software development constraints. 

The be continued. 
Have fun and discuss responsibly :)
