The `sbt-gpg-plugin` will sign all deployed artifacts using the configured PGP key pairs.  The plugin will automatically wire into your build, all you need to do is create and configure a PGP key pair.

## Generating a Key-Pair

To generate a key, you first need a passphrase for the key.

_While some may want the feature to create a key without a passphrase, this plugin will not support that.   The purpose of this plugin is to promote security and authentication.  If you're not using a passphrase on you're key, you're not helping._

### Configuring a Passphrase

Place your passphrase configuration into your `~/.sbt/gpg.sbt` file:
    
    gpgPassphrase := Some(Array('t','e','s','t'))

The passphrase *must* be an Array of characters.  This is to offer the best protection possible in the JVM.  

_Note: If you're worried about your passphrase, see the article [Using Command Line GPG].  You can set up a gpg key and have SBT shell out to the `gpg` command.   This can be quite efficient when using a gpg-agent to avoid retyping your passphrase._

### Generating the key-pair

Next start sbt.   In the prompt, enter the following:

    > gpg-gen-key your@email.com Your Name Here

This will create a new public/secret key pair for you using the configured passphrase in the default location (`~/.sbt/gpg`).  If you already have a key in place, this will warn you and not generate a new key.

_Note: If you have a GPG key pair (the `~/.gnupg/pubring.gpg` and `~/.gnupg/secring.gpg` files exist), then the GPG plugin will assume you want these and prevent you from generating a new key._

## Configuring key-pair locations

If you'd like to use a key that isn't in the standard location, you can configure it in your `~/.sbt/gpg.sbt` file:

    gpgSecretRing := file("/tmp/secring.asc")

    gpgPublicRing := file("/tmp/pubring.asc")