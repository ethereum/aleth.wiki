### Basics

To ensure a high and consistent standard of code, the C++ team employs:

- a strict "no warnings" attitude;
- strict adherence to a specific coding style;
- cpplint adherence;
- a strict peer-review process utilising GitHub's Pull-Request system;
- a comprehensive unit & integration test framework;
- (continuous integration)[https://build.ethdev.com/waterfall] to ensure clean builds on all supported platforms;
- Agile PM methods - either a SCRUM-style tracker (PT) or Kanban-style (Waffle).

All C++-team members should conform to this development methodology.

### Initiation

Everyone should have a GitHub account and possibly PT account. Usage of Waffle comes from signing in through the GitHub account. Communication is done mostly through Skype, though IRC will be used increasingly.

Make sure you ask Gavin for your GtHub account to be added to the cpp-repository, and for the PT account to be added to your project as required. Any team member may add you to the Skype groups as required. You should at least be in: Berlin Coders and ETHDEV on Skype and #ethereum-dev on IRC.

### Coding Style

The C++ coding style is defined [here](https://raw.githubusercontent.com/ethereum/cpp-ethereum/develop/CodingStandards.txt). It should be read thoroughly, understood and respected at all times.

### No Warnings, cpp-lint

All patches submitted and merged must compile on all platforms with no warnings. cpp-lint should analyse it and find no issues (false positives notwithstanding).

### Peer Review

Our peer review process presently involves: submitting a GHPR (GitHub Pull Request) to the main repository, tagging it with "needsreview", enrolling another team member to review the PR and wait until they switch the tag with "looksgood" or "gotissues". In the case of "gotissues", alter the PR to address the issues and repeat. In the case of "looksgood", it will be reviewed by me, potentially go through the "gotissues" cycle again and eventually be merged into the develop branch.

Once we are happy that develop branch is stable attains a particular milestone, we merge into master branch which automatically updates all of the download links on the website.

### Testing

All self-contained units should include a suite of unit tests. Protocol additions should have the test data be in the tests repository. All other components should have a set of custom tests in the tests directory.

When unit tests are difficult, integration tests should be included in the same place.

### CI

No patch should be submitted unless it builds cleanly on all platforms of the (CI system)[https://build.ethdev.com/waterfall].

### Agile PM

As a team member you and anyone else in your project should, as a whole, elect to use either Pivotal Tracker (a SCRUM-like time & task tracking system that works in parallel to GitHub's issues tracker) or Waffle (a Kanban-like task tracking system that works on top of GitHub's issues tracker).

You must use one or the other.

### In General

Fix things in the code base as you see them. If you see a bug, even if it's not your "territory", treat the whole code as your responsibility and fix. Same goes for coding style. And documentation. And tests. And code reviews.

### Language

In general use British English, and keep thesaurus.com handy for helping with nomenclature.