By default, the `xsbt-gpg-plugin` will use the `gpg` command line utility.   GPG is the GNU project's PGP implementation.   It provides great support and is available on many platforms.   The `xsbt-gpg-plugin` also supports [Bouncy Castle](http://www.bouncycastle.org/) a pure Java implementation of PGP.  See [Using Bouncy Castle PGP]

## Creating a key pair

Simply run the command:

    gpg --gen-key

## Configuring `xsbt-gpg-plugin`

The gpg plugin needs to know where the `gpg` executable is to run.  On linux/mac it will look for a `gpg` executable on the path and in windows it will look for a `gpg.exe` executable on the path.   To configure a different location, place the following in your `~/.sbt/gpg.sbt` file:

    gpgCommand := "/path/to/gpg"

By default, the gpg plugin will use the default private keys from the standard gpg keyrings.   If you'd like to use a different private key for signing artifacts, add the following to your `~/.sbt/gpg.sbt` file:

    gpgSecretRing := file("/path/to/my/secring.gpg")

There is currently no way to choose a non-default key from the keyring.

## Using gpg-agent

The gpg plugin assumes the use of the `gpg-agent` daemon for entering the pasphrase.  Consult your OSes documentation on using the gpg-agent.   If you do not want to install the gpg-agent, you can configure your passphrase in your `~/.sbt/gpg.sbt` file:

    gpgPassphrase := Some(Array('M', 'y', 'P', 'a', 's', 's', 'p', 'h', 'r', 'a', 's', 'e'))

_Note: The passphrase *must* be an array of characters.   It's midly more secure.  We hope to provide even more secure ways of storing passphrases in the future._

If the passphrase is configured for the gpg plugin, then it will use the Bouncy Castle java library rather than the `gpg` command line tool.