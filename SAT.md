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

On the left side, one can see the original text split by sentences. As a suggestion for a further simplification, the longest ones are highlighted. The "Lex Simps" tab highlight the words marked as difficult for which the system can give a suggestion. The "Synt Simps" tab runs the [syntactic simplification engine](https://github.com/SIMPATICOProject/SimpaticoTAEServer) and shows the output for each sentences of the text. The "Defs" tab provides definitions for complex words. Finally, the "Wiki links" tab run [The Wiki Machine](https://bitbucket.org/fbk/twm-lib) to extract links to Wikipedia for the entities in the text.
Under the text, a chart gives statistics on part of speech tags.


On the right side, the first part contains statistics on the given text. The "Difficulty levels" section provides shallow information about the readability. In the third section, some aspects of the readability are investigated and the corresponding values are given.

* `propositionsAvg`: average number of clauses for each sentence
* `subordinateRatio`: ratio between subordinate and coordinate clauses
* `ttrValue`: token-type ratio, showing the linguistic richness of the text
* `density`: lexical density, ratio between content and functional words
* `wordsAvg`: average number of words for each sentence
* `deppAvg`: average depth of the syntactic tree

The last section, "Linguistic annotations" contains part-of-speech tags and dependency information for the input text.