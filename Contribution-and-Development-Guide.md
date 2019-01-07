Starting with Electrum-ZCL version 1.0.7 (Z!1.0.7), we are building on top of upstream Electrum 3.1.1, and we are adopting a simplified Git Flow workflow.

Single followup commits may go directly to [`develop` branch](https://github.com/z-classic/electrum-zcl/tree/develop), _feature-_ or _fix-_ branches may be necessary for larger changes over multiple commits with different developers. (REFERENCE: [simplifiedGitFlow.md](https://gist.github.com/vxhviet/9c4a522921ad857406033c4125f343a5#file-simplifiedgitflow-md))

ALL development should branch off from `develop` and be merged back there before making it back to `master` for deployment with proper _release-_ tags. If any hotfix is needed, it will branch off from master and once tested ready for production will be merged back to both `master` and `develop` branches with _hotfix-_ tags.

Ongoing development on [Shielded Transactions](https://github.com/z-classic/electrum-zcl/wiki/Shielded-Transactions) and [necessary tests](https://github.com/z-classic/electrum-zcl/issues/5) for them is slated for a future Electrum-ZCL 1.1 release.

Participation in the Zclassic project is subject to a 
[Code of Conduct](https://github.com/z-classic/zclassic/blob/master/code_of_conduct.md).
