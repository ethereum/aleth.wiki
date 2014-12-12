### Basics

To ensure a high and consistent standard of code, the C++ team employs:

- a strict "no warnings" attitude;
- strict adherence to a specific coding style;
- cpplint adherence;
- a strict peer-review process utilising GitHub's Pull-Request system;
- a comprehensive unit & integration test framework;
- continuous integration to ensure clean builds on all supported platforms;
- Agile PM methods - either a SCRUM-style tracker (PT) or Kanban-style (Waffle).

All C++-team members should conform to this development methodology.

### Coding Style

The C++ coding style is defined in github.com/ethereum/cpp-ethereum/Coding Standards.txt. It should be read thoroughly, understood and respected at all times.

### No Warnings, cpp-list

All patches submitted and merged must compile on all platforms with no warnings. cpp-lint should analyse it and find no issues (false positives notwithstanding).

### Peer Review

Our peer review process presently involves: submitting a GHPR (GitHub Pull Request) to the main repository, tagging it with "needsreview", enrolling another team member to review the PR and wait until they switch the tag with "looksgood" or "gotissues". In the case of "gotissues", alter the PR to address the issues and repeat. In the case of "looksgood", 