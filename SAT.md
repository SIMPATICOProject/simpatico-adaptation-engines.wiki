The `simpatico-adaptation-engines` project also includes the Simpatico Authoring Tool, a web interface where the civil servant can type a text in Italian, English, Spanish or Galician and can obtain useful information about its complexity.

To run the SAT, just execute the [SimpaticoApplication.java](https://github.com/SIMPATICOProject/simpatico-adaptation-engines/blob/master/src/main/java/eu/simpaticoproject/adaptation/SimpaticoApplication.java) file.

You can specify a custom configuration file and a custom port by adding two options to the VM:

```
-Dconfig.file=/path/to/config-file
-Dserver.port=PORT
```

There is a default setting file, called [simpatico-default.props](https://github.com/SIMPATICOProject/simpatico-adaptation-engines/blob/master/src/main/resources/simpatico-default.props), written as a Java properties file.

Properties starting by a language code apply only to that language, while properties starting with `all` apply to all pipelines. There are three properties (`ml_address`, `ml_min_confidence`, `syntsimp_annotators`, `supportedLanguages`) that are relative to the whole program and not related to a particular language.

After running the server, surf to [http://localhost:PORT/simp-engines/tae/webdemo/index.html](http://localhost:PORT/simp-engines/tae/webdemo/index.html) to run the demo.

### The web interface

![Text screen](https://raw.githubusercontent.com/SIMPATICOProject/simpatico-adaptation-engines/master/src/main/resources/screen1.png)

In the main screen, a user can enter a text and select which kind of information to show. There are also some sentences that can be used as examples to test the demo.

After pressing the blue button, the text is analyzed.

![Readability screen](https://raw.githubusercontent.com/SIMPATICOProject/simpatico-adaptation-engines/master/src/main/resources/screen2.png)

