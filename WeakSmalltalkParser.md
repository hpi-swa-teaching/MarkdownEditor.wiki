# Problem
The normal Smalltalk parser `SHParserST80` marks the usages of undefined classes / lokal variables as invalid. While this is the desired behavior in most use cases, code blocks of a markdown editor often contain partial code only.

[[images/weaksmalltalkparser_undefined_variable.png]]

# Solution
To work around this issue, the `WeakSmalltalkParser` class, which inherits from the `SHParserST80`, was introduced. It overrides some internal methods to simply accept the usage of undefined classes / lokal variables. This is however somewhat problematic, since most of the overriden methods are likely to be considered internal and will probably change significantly in the future. We (second team) had difficulties with migrating it to Squeak 5.3 because of this. Altough there are probably better solutions, we were not able to come up with anything that is both significantly better and cost effective.  