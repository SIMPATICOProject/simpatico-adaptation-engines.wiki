The simpatico-adaptation-engines TAE can be run using the `SimpaticoApplication` class. By default, the class load the values included in `application.properties` and in `simpatico-default.props` files.

The first one (`application.properties`) contains settings used by the webserver. The second one (`simpatico-default.props`) is used by the TAE (former dashboard). If the `config.file` property is filled in the `application.properties` file, the specified path is loaded after the default properties file.

The properties file can contain:

* `supportedLanguages`: a list of comma-separated supported languages (for example, `en, it, es`).
* `ml_address`: the address of TWM language guesser (see [this website](https://bitbucket.org/cgiuliano/twm-service) for more information).
* `ml_min_confidence`: confidence for the language guesser.

Then you can configure the settings for the languages, using the format `XX.property`, where `XX` is the language and `property` is the [Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/) property. You can use `all` as the language name to set a property for all languages.