## Current LTS series

The current LTS series is [1.1.x](https://github.com/podofo/podofo/tree/1.1.x). Next LTS release will be picked on no earlier than 2028. Refer to the [Release Lifecycle & API Stability](https://github.com/podofo/podofo/wiki/PoDoFo-Release-Lifecycle-&-API-Stability) notes for more details.

PoDoFo development is currently mostly run by the project [maintainer](https://github.com/ceztko), supported by a small community of developers that submits their contribution through GitHub pull requests. Part of the work on features is financed by contractors, where release management, bug fixing of GitHub [issues](https://github.com/podofo/podofo/issues) and patches reviewing is most often done on a voluntarily base. Because the access to the source is not equal, as it often happens in small projects, conditions will be created so high quality contributions and sound ideas will get prioritized and receive a prompt feedback. As there's [no warranty](https://github.com/podofo/podofo/tree/master?tab=readme-ov-file#no-warranty), don't expect releases will be rushed to fix bugs, 0-day vulnerabilities or respond to CVE bulletins.

## Software life cycle and API stability

Because of limited time available, the high frequency/intensive development happens in the [master](https://github.com/podofo/podofo/tree/master) branch, with maintenance branches, such as [1.0.x](https://github.com/podofo/podofo/tree/1.0.x), [0.10.x](https://github.com/podofo/podofo/tree/0.10.x) or the legacy [0.9.x](https://github.com/podofo/podofo/tree/0.9.x) branch that have a slower development pace and are mostly limited to security and critical bugs fixes. Maintenance branches are guaranteed to be API/ABI stable, unless a more compelling reason to break those is determined. Point releases are published on reaching of substantial improvements and goals, determined by the maintainer. At any given time, only a single `major.minor.x` release series is designated for [Long Term Support](https://github.com/podofo/podofo/wiki#current-lts-series) (_LTS_), meaning that series will receive at least 2 years of critical support on its maintenance branch since the moment it is picked.

Work on `master` is tested automatically on [public](https://github.com/podofo/podofo/tree/master/test/unit) and private unit testing suites. Starting with 1.0.0 release, the code on `master` is also featuring a _protected_ API, meaning that API will stay stable with limited circumstances where breakage may still happen, namely:
- recently added code or code that didn't mature enough;
- rarely used/required methods/fields, at the discretion of the maintainer;
- API that are semantically wrong or disrespectful of PDF specification;
- API that by nature cause severe performance penalties; 
- protected methods for classes that have no public constructors.