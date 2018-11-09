**Baseline Template** ("baseline"): A virtual machine template representing the state of a particular deployment platform at a particular moment in time. Baselines are identified by the "-baseline" specifier appended to the platform tag, e.g. "centos7-baseline", "ubuntu16-baseline", followed with the version specifier indicating date and interation, e.g. "centos7-baseline-2018-1107-1" ("the Centos 7 baseline VM template as it existed in its first iteration on 11/7/2018").

**Deployment Platform** ("platform"): A specific version of a particular operating system distribution, with a documented set of common configuration rules applied, providing a stable, secure, well-known foundation upon which application services can then be deployed. Deployment platforms are identified by platform tags, e.g. "centos7", "ubuntu16".

**Identifier** ("id", "tag", "slug", "keyword"): A simple short string used to identify a particular object or concept, e.g. "centos7", "splunkf". Identifiers stand on their own, as opposed to specifiers, which are always applied in the context of a particular identifier.

**Specifier**: A simple short string applied to an identifier, usually by hyphenation, that modifies or expands the meaning of the identifier, e.g. "-baseline" applied to "centos7" producing "centos7-baseline".
