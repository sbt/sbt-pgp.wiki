The xsbt-gpg-plugin is used to sign artifacts before publishing them to a maven repository.   This is a way of signing that artifacts placed onto a remote repository so that your users can trust that you created them.  _Whether or not your users trust *you* is ancillary_.

## Configuring the plugin

To configure the plugin for your projects, place the following in your `~/.sbt/plugins/project/build.scala` file:

    import sbt._
    object PluginDef extends Build {
      override def projects = Seq(root)
      lazy val root = Project("plugins", file(".")) dependsOn(gpg)
      lazy val gpg = file("git://github.com/jsuereth/xsbt-gpg-plugin.git#0.2")
    }

## Using the xsbt-pgp-plugin

The GPG plugin supports two PGP utilities:  GPG and Bouncy Castle.

* [GPG](https://github.com/jsuereth/xsbt-gpg-plugin/wiki/Using-GPG)
  * If you're already using GPG for encryption and validation, then it's easiest to continue.
  * If you prefer GNU tools and shelling to the command line.
* [Bouncy Castle](https://github.com/jsuereth/xsbt-gpg-plugin/wiki/Using-Bouncy-Castle)
  * If you have never signed a file and have no idea what GPG or PGP stand for then you should use BC.
  * If you want a JVM-only no-external-tools configuration.

