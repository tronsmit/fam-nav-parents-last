# fam-nav-parents-last
Webtrees module that shows families with spouses before families with parents in the sidebar

See [this topic](https://www.webtrees.net/index.php/forum/help-for-2-0/35693-side-block-modification#84996) on the forum

## Compatibility

| Module version | webtrees version | Notes |
| --- | --- | --- |
| *(unversioned)* | 2.0.0 – 2.2.2 | Original forum example (prior to `RelationshipService` being passed to `sidebar-family`). Available in git history ([commit `b4be8d6`](https://github.com/tronsmit/fam-nav-parents-last/tree/b4be8d6ad59f5c1c84511b784e8dd5a135d47bf4)). |
| **1.0.0** *(current)* | 2.2.3 – 2.2.7 | Adds `RelationshipService` parameter, version metadata, and `latest-version.txt` for Custom Module Manager. |
| **1.1.0** *(upcoming)* | 2.2.3 – 2.3.x *(in dev)* | Adds support for webtrees 2.3 (`family-nav` view rename and `RelationshipService::familyGroups()`). |
