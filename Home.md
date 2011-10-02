The xsbt-gpg-plugin is used to sign artifacts before publishing them to a maven repository.   This is a way of signing that artifacts placed onto a remote repository so that your users can trust that you created them.  _Whether or not your users trust *you* is ancillary_.

The GPG plugin supports two PGP utilities:  GPG and Bouncy Castle.

* GPG (command line)
  * If you're already using GPG for encryption and validation, then it's easiest to continue.
  * See [Using GPG](https://github.com/jsuereth/xsbt-gpg-plugin/wiki/Using-GPG)
* Bouncy Castle (pure java)
  * If you have never signed a file and have no idea what GPG or PGP stand for then you should use BC.
  * [Bouncy Castle](https://github.com/jsuereth/xsbt-gpg-plugin/wiki/Using-Bouncy-Castle)

