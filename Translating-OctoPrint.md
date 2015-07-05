Starting with version 1.2.0 OctoPrint is ready for being translated into various languages. In order to contribute a translation you have basically two options, online and locally via Github pull request. In any case please **always make sure of the following points**:

* Keep whitespace like in the source, e.g. newlines
* Keep/use HTML tags like in the source, e.g. `<strong>...</strong>`
* Keep placeholders like `%(...)d`, `%(...)s` etc intact (just move them where they belong to in your target language, their names should hopefully be self explanatory -- if not please ask!)
* Since OctoPrint is mostly targeted at the hobby segment of users, use the informal version of your language (if it distinguishes between formal and informal for "you" etc) for now. I'll keep looking into if it's somehow possible to distinguish between a formal and an informal version of the language, but until I find a way to do this, OctoPrint will pretend to be the buddy of it's users -- just think of how IKEA does it ;)
* The application name "OctoPrint" is also a translatable string in order to allow you to migrate it into a different writing system (e.g. cyrillic, katakana...). Please make sure it stays recognizable nevertheless, e.g. leave it as is unless you absolutely have to adjust it to your writing system.

## Online

OctoPrint uses [Transifex](https://www.transifex.com) for allowing easy translations via a web frontend. If you want to add a new or improve on an existing language within OctoPrint and don't yet have an account, please [sign up](https://www.transifex.com/signup/contributor/) for a Transifex account first. After that, navigate to [OctoPrint's project page on Transifex](https://www.transifex.com/projects/p/octoprint). There you can either request the addition of a new language or -- by clicking on an existing one -- request to be added to that language's translation team. After your request has been accepted you'll be able to contribute translations :)

## Locally

You can also contribute to OctoPrint's translations locally. You should be comfortable with editing [gettext PO files](https://en.wikipedia.org/wiki/Gettext) for that, since this is what OctoPrint uses. There exist various editors for comfortably editing these files (e.g. [Poedit](https://en.wikipedia.org/wiki/Poedit)), but you may also just use your preferred text editor.

Start off by forking OctoPrint into your own Github account, then cloning that forked version and changing into the directory:

    git clone git@github.com:your_username/OctoPrint.git
    cd OctoPrint
    virtualenv venv
    source venv/bin/activate

In order to be able to refresh the pot file you must run

    pip install -e .[develop]

The PO template file resides under `translations/messages.pot`, each language's PO file can be found under `translations/<language code>/LC_MESSAGES/messages.po`. Before starting on a translation you should always make sure that the PO template file is up to date and the PO files are updated accordingly, so always do a `git pull` first, then make sure the resources are really up to date. OctoPrint's `setup.py` script includes a couple of custom commands to help here. Using

    python setup.py babel_refresh

you can perform a fresh extraction of all translatable strings from OctoPrint's source and update all PO files. From there you can edit your language's translation. If it's not yet available, you can create it via

    python setup.py babel_new --locale=<locale>

You might want to check from time to time that everything looks fine. To do that, compile the translation into their MO and JS equivalents and "bundle" them with OctoPrint:

    python setup.py babel_compile
    python setup.py babel_bundle --locale=<locale>

Then startup OctoPrint (`octoprint`) and take a look at your translation results. To request a specific locale to display the UI in, you may append the query parameter `l10n` with the desired locale to OctoPrint's URL, e.g.

    http://localhost:5000/?l10n=de

Alternatively you can select that locale in OctoPrint's "Appearance" settings or your user's Usersettings.

When you are done, create a language pack for your translation:

    python setup.py babel_pack --locale=<locale>

This will create a ZIP file for you called `OctoPrint-i18n-<locale>-<timestamp>.zip` in the `translations` folder which can be installed by other OctoPrint users. A language pack repository similar to the plugin repository will soon be made available to share these language packs, for now it is suggested to upload the file somewhere and announce its availability on the Mailinglist and the G+ Community so others will know about it.

### Transifex integration

You might also want to take a look at the [Transifex client](http://docs.transifex.com/developer/client/) which integrates wonderfully with a fresh OctoPrint git checkout. You can install it via `pip`:

    pip install transifex-client

Then (from your OctoPrint source directory) initialize the client:

    tx init

After that all `tx` commands will work (see `tx --help` or [the online help](http://docs.transifex.com/developer/client/) for how to use it).

To pull the current translation of the locale you wish to translate, do

    tx pull -l <locale>

Then edit your translation files either in your favourite text editor or with something like Poedit. Check if everything looks good (see above). If yes, push your changes:

    tx push -l <locale>

No need to issue a pull request, your changes will automatically be integrated into OctoPrint the next time the language files are updated by me.

## Checking your translation

If you have made changes to the translation files, you might want to check how everything looks. To do this, first follow the steps [on how to checkout everything locally](#locally), then pull in your translations, either by using the [Transifex client](#transifex-integration) (if you did the translation via its web interface) or by manually copying the ``po`` file to `translations/<language code>/LC_MESSAGES/messages.po`.

Then compile the translation into their MO and JS equivalents and make them available to OctoPrint:

    python setup.py babel_compile
    python setup.py babel_bundle --locale=<locale>

Start up OctoPrint and take a look at your translation results. To request a specific locale to display the UI in, you may append the query parameter `l10n` with the desired locale to OctoPrint's URL, e.g.

    http://localhost:5000/?l10n=de

