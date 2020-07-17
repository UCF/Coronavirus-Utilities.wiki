## Navigation
- [Installation requirements](#installation-requirements)
- [Installation instructions](#installation-instructions)

-----

## Installation requirements

This plugin is developed and tested against WordPress 5.3+ and PHP 7.0+.

While this plugin should work against any server running the [minimum requirements for WordPress installations](https://wordpress.org/about/requirements/), we cannot guarantee compatibility with, or provide support for, installations on non-LAMP stacks (e.g. Windows installations).

### Theme
The [Coronavirus Child Theme](https://github.com/UCF/Coronavirus-Child-Theme/) *must* be activated for this plugin to function properly.

### Required plugins
These plugins *must* be activated for Coronavirus Utilities to function properly.

- Advanced Custom Fields PRO
- [UCF Email Editor Plugin](https://github.com/UCF/UCF-Email-Editor-Plugin)

### Supported plugins
The plugins listed below are extended upon in this plugin--this may include custom layouts for feeds, additional functionality, etc.  These plugins are not technically required on sites running this plugin, and shouldn't be activated on sites that don't require their features.  A plugin does not have to be listed here to be compatible with Coronavirus Utilities.

For more information on how these plugins are extended in Coronavirus Utilities, please see our [[Plugin Extensions and Overrides docs|Plugin Extensions and Overrides]].

- WordPress SEO (Yoast)

-----

## Installation instructions

Before getting started: make sure you've satisfied all the [installation requirements](#installation-requirements), and that any required plugins or recommended plugins that you wish to use are **installed and activated**.

1. Install the plugin:**

    - **via Github Updater**

      This plugin supports installation and updates via the [Github Updater plugin](https://github.com/afragen/github-updater).  See their documentation for more information on setup and usage.  (Requires PHP 5.6.0+)

    - **via standard (manual) installation**

      Download the plugin .zip file here: [https://github.com/UCF/Coronavirus-Utilities/archive/master.zip](https://github.com/UCF/Coronavirus-Utilities/archive/master.zip)

      Unzip and upload the plugin files to your WordPress instance's `wp-content/plugins/` directory.

      Alternatively, upload the .zip file using the WordPress plugins interface directly:
        - **On single sites:** navigate to Plugins > Add New.
        - **On multisite instances:** navigate to Network Admin > Plugins > Add New.

    - **via [WP-CLI](http://wp-cli.org/)**

      `$ wp plugin install https://github.com/UCF/Coronavirus-Utilities/archive/master.zip`

      See the [WP-CLI docs](https://developer.wordpress.org/cli/commands/plugin/install/) for more information.

2. Activate the plugin: from your site's admin, click "Plugins" in the admin menu, find Coronavirus Utilities in the list of plugins, and click "Activate".
3. Download this plugin's [ACF config file](https://github.com/UCF/Coronavirus-Utilities/blob/master/dev/acf-export.json), and import field groups using the ACF importer under Custom Fields > Tools.

That's it! Now you're ready to start using this plugin.

** Note that this plugin is not deployed to the WordPress plugin directory, and therefore will not notify you of plugin updates, unless you are using Github Updater.  You are responsible for keeping your copy of this plugin up-to-date with bugfixes and other new releases.

