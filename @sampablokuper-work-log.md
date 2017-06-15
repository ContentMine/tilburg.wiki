## 2017-06-13

```
$ wget https://github.com/petermr/norma/raw/8ceac7e933f96d5753d2e1d9656ddf398bd7407f/target/norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar
$ git clone git@github.com:ContentMine/tilburg.git
$ cd tilburg
$ tree publicPapers
publicPapers
├── 10_1186_s13643-015-0004-8.pdf
├── 1749-8546-7-5-S2.pdf
├── 6400831a.pdf
├── copas.pdf
├── hetpub-compact.pdf
├── journal_club_-_spiegelhalter_stats_in_med_funnel_plots.pdf
├── papers.md
├── PHM_2011_9.pdf
├── Publication bias.pdf
├── pub_text.pdf
├── sjart_st0061.pdf
└── uk09_palmer_handouts.pdf

0 directories, 12 files
$ java -jar ../norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project publicPapers  --fileFilter '.*/(.*).pdf' --makeProject '(\1)/fulltext.pdf'
$ tree publicPapers
├── 10_1186_s13643-015-0004-8
│   └── fulltext.pdf
├── 1749-8546-7-5-S2
│   └── fulltext.pdf
├── 6400831a
│   └── fulltext.pdf
├── copas
│   └── fulltext.pdf
├── hetpub-compact
│   └── fulltext.pdf
├── journal_club_-_spiegelhalter_stats_in_med_funnel_plots
│   └── fulltext.pdf
├── papers.md
├── PHM_2011_9
│   └── fulltext.pdf
├── Publication bias
│   └── fulltext.pdf
├── pub_text
│   └── fulltext.pdf
├── sjart_st0061
│   └── fulltext.pdf
└── uk09_palmer_handouts
    └── fulltext.pdf

11 directories, 12 files
$
$ # Great! This is expected behaviour, per
$ # https://discuss.contentmine.org/t/extracting-data-from-tilburg-funnel-plot-diagrams/386/12
$ # Unfortunately, the next command shown at that URL is not successful:
$
$ java -jar ../norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project publicPapers  -i fulltext.pdf -outputDir publicPapers --transform pdf2svg
0    [main] ERROR org.xmlcml.cproject.args.DefaultArgProcessor  - Unknown arg: (-outputDir), trying to recover
2    [main] ERROR org.xmlcml.cproject.args.DefaultArgProcessor  - Parsing failed at: (publicPapers), expected "-" trying to recover
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
48   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/10_1186_s13643-015-0004-8/fulltext.pdf
.java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
51   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/1749-8546-7-5-S2/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
56   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/6400831a/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
61   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/PHM_2011_9/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
63   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/Publication bias/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
65   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/copas/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
76   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/hetpub-compact/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
78   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/journal_club_-_spiegelhalter_stats_in_med_funnel_plots/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
80   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/pub_text/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
82   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/sjart_st0061/fulltext.pdf
java.lang.RuntimeException: Must give output directory
	at org.xmlcml.norma.NormaTransformer.applyPDF2SVGToCurrentInputFile(NormaTransformer.java:527)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput0(NormaTransformer.java:404)
	at org.xmlcml.norma.NormaTransformer.transformSingleInput(NormaTransformer.java:355)
	at org.xmlcml.norma.NormaTransformer.transformSingleInputFile(NormaTransformer.java:228)
	at org.xmlcml.norma.NormaTransformer.runTransform(NormaTransformer.java:220)
	at org.xmlcml.norma.NormaArgProcessor.runTransform(NormaArgProcessor.java:251)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at org.xmlcml.cproject.args.DefaultArgProcessor.instantiateAndRunMethod(DefaultArgProcessor.java:1177)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runMethodsOfType(DefaultArgProcessor.java:1072)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runRunMethodsOnChosenArgOptions(DefaultArgProcessor.java:1053)
	at org.xmlcml.cproject.args.DefaultArgProcessor.runAndOutput(DefaultArgProcessor.java:1241)
	at org.xmlcml.norma.Norma.run(Norma.java:25)
	at org.xmlcml.norma.Norma.main(Norma.java:20)
84   [main] ERROR org.xmlcml.norma.NormaTransformer  - BAD TRANSFORM (Must give output directory) publicPapers/uk09_palmer_handouts/fulltext.pdf
$
$ # Fixing the typo (--outputDir instead of -outputDir) resolves this:
$
$ java -jar ../norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project publicPapers  -i fulltext.pdf --outputDir publicPapers --transform pdf2svg
0    [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
45   [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/10_1186_s13643-015-0004-8/fulltext.pdf to publicPapers/10_1186_s13643-015-0004-8/svg
1 = 6067 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
6221 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/10_1186_s13643-015-0004-8/svg/images/fulltext.p1.i1.png
6443 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
8841 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 16634 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/10_1186_s13643-015-0004-8/svg/images/fulltext.p4.i1.png
5 = 6 = 19996 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/10_1186_s13643-015-0004-8/svg/images/fulltext.p6.i1.png
7 = 21105 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/10_1186_s13643-015-0004-8/svg/images/fulltext.p7.i1.png

21366 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
21376 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/10_1186_s13643-015-0004-8/svg/outputTop/fulltext
.21376 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
21377 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/1749-8546-7-5-S2/fulltext.pdf to publicPapers/1749-8546-7-5-S2/svg
1 = 23460 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
23460 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
23643 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 
24390 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
24390 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/1749-8546-7-5-S2/svg/outputTop/fulltext
24391 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
24391 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/6400831a/fulltext.pdf to publicPapers/6400831a/svg
1 = 25806 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
25829 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 
29344 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
29344 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/6400831a/svg/outputTop/fulltext
29345 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
29345 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/PHM_2011_9/fulltext.pdf to publicPapers/PHM_2011_9/svg
1 = 31802 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
31817 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 7 = 8 = 9 = 10 = 11 = 
43902 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
43902 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/PHM_2011_9/svg/outputTop/fulltext
43903 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
43904 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/Publication bias/fulltext.pdf to publicPapers/Publication bias/svg
1 = 45034 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
45035 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
45035 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: ri
45604 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 45613 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BMC
3 = 4 = 5 = 6 = 46966 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/Publication bias/svg/images/fulltext.p6.i1.png
7 = 8 = 9 = 10 = 11 = 12 = 48464 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/Publication bias/svg/images/fulltext.p12.i1.png
13 = 14 = 15 = 16 = 
49737 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
49737 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/Publication bias/svg/outputTop/fulltext
49738 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
49741 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/copas/fulltext.pdf to publicPapers/copas/svg
50042 [main] WARN  org.apache.pdfbox.pdfparser.NonSequentialPDFParser  - PDF file 'publicPapers/copas/fulltext.pdf' does not allow extracting content.
1 = 2 = 52490 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
52505 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
52523 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
3 = 4 = 5 = 6 = 7 = 8 = 9 = 10 = 11 = 12 = 13 = 14 = 15 = 16 = 
56732 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
56732 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/copas/svg/outputTop/fulltext
56733 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
56733 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/hetpub-compact/fulltext.pdf to publicPapers/hetpub-compact/svg
1 = 58421 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 58788 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p2.i1.png
3 = 4 = 5 = 59190 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p5.i1.png
59429 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p5.i2.png
59675 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p5.i3.png
6 = 59833 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p6.i1.png
60069 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p6.i2.png
60113 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p6.i3.png
7 = 60171 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p7.i1.png
60230 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p7.i2.png
60285 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p7.i3.png
8 = 60384 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p8.i1.png
9 = 10 = 11 = 61236 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p11.i1.png
61608 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p11.i2.png
61949 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p11.i3.png
62318 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p11.i4.png
12 = 13 = 14 = 15 = 16 = 17 = 63695 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p17.i1.png
63792 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p17.i2.png
63937 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p17.i3.png
18 = 19 = 20 = 21 = 64868 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p21.i1.png
65156 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p21.i2.png
22 = 65482 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p22.i1.png
65685 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/hetpub-compact/svg/images/fulltext.p22.i2.png
23 = 24 = 
66193 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
66193 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/hetpub-compact/svg/outputTop/fulltext
66194 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
66194 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/journal_club_-_spiegelhalter_stats_in_med_funnel_plots/fulltext.pdf to publicPapers/journal_club_-_spiegelhalter_stats_in_med_funnel_plots/svg
1 = 68181 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 5 = 6 = 7 = 8 = 9 = 10 = 11 = 12 = 13 = 14 = 15 = 16 = 17 = 18 = 
73171 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
73171 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/journal_club_-_spiegelhalter_stats_in_med_funnel_plots/svg/outputTop/fulltext
73171 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
73172 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/pub_text/fulltext.pdf to publicPapers/pub_text/svg
1 = 2 = 75285 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
3 = 75782 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/pub_text/svg/images/fulltext.p3.i1.png
76228 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/pub_text/svg/images/fulltext.p3.i2.png
4 = 5 = 6 = 7 = 8 = 9 = 77947 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/pub_text/svg/images/fulltext.p9.i1.png
78353 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/pub_text/svg/images/fulltext.p9.i2.png
10 = 11 = 79025 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/pub_text/svg/images/fulltext.p11.i1.png
12 = 13 = 
79676 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
79676 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/pub_text/svg/outputTop/fulltext
79676 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
79676 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/sjart_st0061/fulltext.pdf to publicPapers/sjart_st0061/svg
1 = 2 = 3 = 4 = 5 = 82926 [main] ERROR org.xmlcml.font.NonStandardFontManager  - ****************** Null Font Descriptor : org.apache.pdfbox.pdmodel.font.PDType3Font@22004654
       FURTHER ERRORS HIDDEN
82928 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82929 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82930 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82931 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82932 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82932 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82933 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82933 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82934 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82935 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82935 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82936 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82937 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82937 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82938 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82938 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82939 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82939 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82940 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82940 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82941 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82941 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82942 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82942 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82943 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82943 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82944 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82945 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82946 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82946 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82947 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82948 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82949 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82950 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82950 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82952 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82952 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82953 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82954 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82955 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82956 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82957 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82957 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82958 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82958 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82959 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82959 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82960 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82961 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82961 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82962 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
82962 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
6 = 7 = 8 = 9 = 10 = 84829 [main] ERROR org.xmlcml.font.NonStandardFontManager  - ****************** Null Font Descriptor : org.apache.pdfbox.pdmodel.font.PDType3Font@13db2bc5
       FURTHER ERRORS HIDDEN
84830 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84831 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84831 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84832 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84833 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84834 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84834 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84834 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84835 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84835 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84902 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84903 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84903 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84904 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84904 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84904 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84905 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84905 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84906 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84906 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84906 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84907 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84907 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84916 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84916 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84917 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84917 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84918 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84920 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84921 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84924 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84925 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84926 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84926 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84928 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84929 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84931 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84932 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84932 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84932 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84933 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84940 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84941 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84941 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84942 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84942 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84943 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84943 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84943 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84944 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84945 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84946 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84946 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84949 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84953 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84954 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84955 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84956 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84963 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84964 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84966 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84967 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84967 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84976 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84976 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84977 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84977 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84978 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84979 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84979 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84980 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84981 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84981 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84982 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84988 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84989 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84990 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84990 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84991 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84992 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84993 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84993 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84995 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84996 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
84998 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
11 = 12 = 13 = 85567 [main] ERROR org.xmlcml.font.NonStandardFontManager  - ****************** Null Font Descriptor : org.apache.pdfbox.pdmodel.font.PDType3Font@5b4dd019
       FURTHER ERRORS HIDDEN
85576 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85577 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85578 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85579 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85589 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85589 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85589 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85589 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85590 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85590 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85590 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85590 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85591 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85591 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85591 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85591 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85592 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85592 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85592 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85592 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85593 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85593 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85593 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85593 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85594 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85594 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85594 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85595 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85595 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85596 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85596 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85598 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85599 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85599 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85600 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85600 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85601 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85601 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85601 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85602 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85602 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85603 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85603 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85603 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85603 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85604 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85604 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85604 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85604 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85605 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85605 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85605 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85607 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85608 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85608 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85608 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85608 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85608 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85609 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85609 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85612 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85612 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85613 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85613 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85613 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85613 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85614 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85614 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85614 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85614 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85614 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85615 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85615 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85615 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85615 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85616 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85616 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85616 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85616 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85617 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85617 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
85617 [main] ERROR org.xmlcml.pdf2svg.PDFPage2SVGConverter  - bad font: java.lang.RuntimeException: No currentFontName
14 = 15 = 
86169 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
86169 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/sjart_st0061/svg/outputTop/fulltext
86169 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: publicPapers
86170 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running publicPapers/uk09_palmer_handouts/fulltext.pdf to publicPapers/uk09_palmer_handouts/svg
1 = 87226 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 5 = 6 = 97367 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile publicPapers/uk09_palmer_handouts/svg/images/fulltext.p6.i1.png
7 = 8 = 9 = 
98008 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
98008 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: publicPapers/uk09_palmer_handouts/svg/outputTop/fulltext
$ tree publicPapers
publicPapers
├── 10_1186_s13643-015-0004-8
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p6.i1.png
│           └── fulltext.p7.i1.png
├── 1749-8546-7-5-S2
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       └── fulltext-page3.svg
├── 6400831a
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       └── fulltext-page2.svg
├── copas
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── fulltext-page9.svg
├── hetpub-compact
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page17.svg
│       ├── fulltext-page18.svg
│       ├── fulltext-page19.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page20.svg
│       ├── fulltext-page21.svg
│       ├── fulltext-page22.svg
│       ├── fulltext-page23.svg
│       ├── fulltext-page24.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p11.i1.png
│           ├── fulltext.p11.i2.png
│           ├── fulltext.p11.i3.png
│           ├── fulltext.p11.i4.png
│           ├── fulltext.p17.i1.png
│           ├── fulltext.p17.i2.png
│           ├── fulltext.p17.i3.png
│           ├── fulltext.p21.i1.png
│           ├── fulltext.p21.i2.png
│           ├── fulltext.p22.i1.png
│           ├── fulltext.p22.i2.png
│           ├── fulltext.p2.i1.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p5.i3.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p6.i3.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           ├── fulltext.p7.i3.png
│           └── fulltext.p8.i1.png
├── journal_club_-_spiegelhalter_stats_in_med_funnel_plots
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page17.svg
│       ├── fulltext-page18.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── fulltext-page9.svg
├── papers.md
├── PHM_2011_9
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── fulltext-page9.svg
├── Publication bias
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p12.i1.png
│           └── fulltext.p6.i1.png
├── pub_text
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p11.i1.png
│           ├── fulltext.p3.i1.png
│           ├── fulltext.p3.i2.png
│           ├── fulltext.p9.i1.png
│           └── fulltext.p9.i2.png
├── sjart_st0061
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── fulltext-page9.svg
└── uk09_palmer_handouts
    ├── fulltext.pdf
    └── svg
        ├── fulltext-page1.svg
        ├── fulltext-page2.svg
        ├── fulltext-page3.svg
        ├── fulltext-page4.svg
        ├── fulltext-page5.svg
        ├── fulltext-page6.svg
        ├── fulltext-page7.svg
        ├── fulltext-page8.svg
        ├── fulltext-page9.svg
        └── images
            └── fulltext.p6.i1.png

27 directories, 180 files
$
$ # Remove extraneous material per
$ # http://discuss.contentmine.org/t/extracting-data-from-tilburg-funnel-plot-diagrams/386/15
$
$ inkscape publicPapers/1749-8546-7-5-S2/
$
$ # (Works as expected; no surprises.)
$
$ # Have now reached the end of the steps described at
$ # http://discuss.contentmine.org/t/extracting-data-from-tilburg-funnel-plot-diagrams/386
```

## 2017-06-15

```
$ git status
On branch master
Your branch is ahead of 'spk/master' by 11 commits.
  (use "git push" to publish your local commits)
nothing to commit, working directory clean
$ git log --pretty=oneline | head -n 2
b68ab534a14b3ec5e4d7ce61b4776f9a42a0b95e Update funnels.csv
02ec1c2d57cb0c7c9b1d8bd05959693b95fc3bdd Create funnels.csv
$ cd 2015ori-3
$
$ # Now to start working on the tasks assigned to me in
$ # http://discuss.contentmine.org/t/extracting-data-from-tilburg-funnel-plot-diagrams/386/18
$
$ # First, I am to create a cproject called 'tilburg20170615' from the
$ # 'corpus' directory.
$ # Unfortunately, norma does not allow this to be done in a single step,
$ # AFAIK, without deleting the contents of the source directory. E.g. ...
$
$ # java -jar ~/.local/bin/norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project corpus --fileFilter '.*/(.*).pdf' --makeProject '../tilburg20170615/(\1)/fulltext.pdf'
$
$ # ... would create the cproject output as desired, but annoyingly
$ # also deletes the source ('corpus') directory. See
$ # https://github.com/ContentMine/norma/issues/68
$ 
$ # @petermr confirmed that this is a known issue. I'll use his workaround:
$
$ cp -a corpus tilburg20170615
$ java -jar ~/.local/bin/norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project tilburg20170615 --fileFilter '.*/(.*).pdf' --makeProject '(\1)/fulltext.pdf'
$ tree tilburg20170615/
tilburg20170615/
├── 10.1186_s12885-016-2685-3
│   └── fulltext.pdf
├── 10.1186_s12889-016-3083-0
│   └── fulltext.pdf
├── 10.1186_s13027-016-0058-9
│   └── fulltext.pdf
├── 10.1186_s40064-016-3064-x
│   └── fulltext.pdf
├── 10.1515_med-2016-0052
│   └── fulltext.pdf
├── 10.1515_med-2016-0099
│   └── fulltext.pdf
├── 10.1590_S1518-8787.2016050006236
│   └── fulltext.pdf
├── 10.21053_ceo.2016.9.1.1
│   └── fulltext.pdf
├── 10.2147_AMEP.S116699
│   └── fulltext.pdf
├── 10.2147_BCTT.S94617
│   └── fulltext.pdf
├── 10.2147_NDT.S125367
│   └── fulltext.pdf
├── 10.2147_NDT.S126356
│   └── fulltext.pdf
├── 10.2147_OTT.S101858
│   └── fulltext.pdf
├── 10.2147_OTT.S104775
│   └── fulltext.pdf
├── 10.2147_OTT.S106345
│   └── fulltext.pdf
├── 10.2147_OTT.S107595
│   └── fulltext.pdf
├── 10.2147_OTT.S109540
│   └── fulltext.pdf
├── 10.2147_OTT.S118481
│   └── fulltext.pdf
├── 10.2147_OTT.S122774
│   └── fulltext.pdf
├── 10.2147_OTT.S124417
│   └── fulltext.pdf
├── 10.2147_OTT.S94348
│   └── fulltext.pdf
├── 10.2147_OTT.S95258
│   └── fulltext.pdf
├── 10.2147_OTT.S97436
│   └── fulltext.pdf
├── 10.2147_OTT.S98923
│   └── fulltext.pdf
├── 10.2147_OTT.S99713
│   └── fulltext.pdf
├── 10.3349_ymj.2016.57.5.1260
│   └── fulltext.pdf
├── 10.3390_ijerph13050458
│   └── fulltext.pdf
├── 10.3961_jpmph.16.037
│   └── fulltext.pdf
├── 10.5114_aoms.2016.61916
│   └── fulltext.pdf
└── 10.5812_ircmj.40061
    └── fulltext.pdf

30 directories, 30 files
$ java -jar ~/.local/bin/norma-0.5.0-SNAPSHOT-jar-with-dependencies.jar --project tilburg20170615 -i fulltext.pdf --outputDir tilburg20170615 --transform pdf2svg
0    [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
47   [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1186_s12885-016-2685-3/fulltext.pdf to tilburg20170615/10.1186_s12885-016-2685-3/svg
1 = 6737 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
7049 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12885-016-2685-3/svg/images/fulltext.p1.i1.png
7297 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
11206 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12885-016-2685-3/svg/images/fulltext.p1.i2.png
11416 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 5 = 6 = 7 = 8 = 23836 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12885-016-2685-3/svg/images/fulltext.p8.i1.png
9 = 
28933 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
28934 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1186_s12885-016-2685-3/svg/outputTop/fulltext
.28934 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
28934 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1186_s12889-016-3083-0/fulltext.pdf to tilburg20170615/10.1186_s12889-016-3083-0/svg
1 = 31379 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
31383 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12889-016-3083-0/svg/images/fulltext.p1.i1.png
31400 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
32958 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12889-016-3083-0/svg/images/fulltext.p1.i2.png
33019 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 5 = 6 = 7 = 37711 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s12889-016-3083-0/svg/images/fulltext.p7.i1.png

41695 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
41695 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1186_s12889-016-3083-0/svg/outputTop/fulltext
41695 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
41696 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1186_s13027-016-0058-9/fulltext.pdf to tilburg20170615/10.1186_s13027-016-0058-9/svg
1 = 42991 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
42994 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s13027-016-0058-9/svg/images/fulltext.p1.i1.png
43012 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
44588 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s13027-016-0058-9/svg/images/fulltext.p1.i2.png
44646 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
2 = 3 = 4 = 5 = 6 = 7 = 47510 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s13027-016-0058-9/svg/images/fulltext.p7.i1.png
8 = 
48326 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
48326 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1186_s13027-016-0058-9/svg/outputTop/fulltext
48327 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
48327 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1186_s40064-016-3064-x/fulltext.pdf to tilburg20170615/10.1186_s40064-016-3064-x/svg
1 = 49643 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
49643 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
51970 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i1.png
51994 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BX
52078 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EX
52181 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i2.png
52185 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i3.png
52197 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i4.png
52210 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i5.png
52287 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i6.png
52309 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i7.png
52329 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i8.png
52368 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p1.i9.png
2 = 3 = 4 = 5 = 6 = 7 = 8 = 9 = 59449 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1186_s40064-016-3064-x/svg/images/fulltext.p9.i1.png
10 = 
60564 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
60564 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1186_s40064-016-3064-x/svg/outputTop/fulltext
60564 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
60565 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1515_med-2016-0052/fulltext.pdf to tilburg20170615/10.1515_med-2016-0052/svg
1 = 62777 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0052/svg/images/fulltext.p1.i1.png
2 = 62813 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
62814 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
3 = 4 = 5 = 6 = 
66787 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
66787 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1515_med-2016-0052/svg/outputTop/fulltext
66787 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
66787 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1515_med-2016-0099/fulltext.pdf to tilburg20170615/10.1515_med-2016-0099/svg
1 = 68334 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p1.i1.png
2 = 68367 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
68367 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
3 = 69523 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p3.i1.png
4 = 69803 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i1.png
69838 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i2.png
70002 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i3.png
70051 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i4.png
70074 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i5.png
70077 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i6.png
70080 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i7.png
70083 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p4.i8.png
5 = 70559 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i1.png
70590 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i2.png
70593 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i3.png
70595 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i4.png
70598 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i5.png
70601 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i6.png
70639 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i7.png
70646 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i8.png
70652 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i9.png
70655 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i10.png
70658 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.1515_med-2016-0099/svg/images/fulltext.p5.i11.png
6 = 7 = 
71789 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
71789 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1515_med-2016-0099/svg/outputTop/fulltext
71789 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
71789 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.1590_S1518-8787.2016050006236/fulltext.pdf to tilburg20170615/10.1590_S1518-8787.2016050006236/svg
1 = 73057 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
73057 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 7 = 8 = 9 = 10 = 11 = 
80597 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
80597 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.1590_S1518-8787.2016050006236/svg/outputTop/fulltext
80598 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
80598 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.21053_ceo.2016.9.1.1/fulltext.pdf to tilburg20170615/10.21053_ceo.2016.9.1.1/svg
1 = 82470 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
82470 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: ri
82496 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
84054 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.21053_ceo.2016.9.1.1/svg/images/fulltext.p1.i1.png
2 = 3 = 4 = 87080 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.21053_ceo.2016.9.1.1/svg/images/fulltext.p4.i1.png
5 = 89321 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.21053_ceo.2016.9.1.1/svg/images/fulltext.p5.i1.png
6 = 7 = 
91429 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
91429 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.21053_ceo.2016.9.1.1/svg/outputTop/fulltext
91430 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
91430 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_AMEP.S116699/fulltext.pdf to tilburg20170615/10.2147_AMEP.S116699/svg
1 = 92854 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
92916 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
93128 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
93128 [main] WARN  org.apache.pdfbox.pdmodel.graphics.xobject.PDXObjectImage  - masking getRGBImage returned NULL
93128 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_AMEP.S116699/svg/images/fulltext.p1.i1.png
93159 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
93159 [main] WARN  org.apache.pdfbox.pdmodel.graphics.xobject.PDXObjectImage  - masking getRGBImage returned NULL
93159 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_AMEP.S116699/svg/images/fulltext.p1.i2.png
93214 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
93215 [main] WARN  org.apache.pdfbox.pdmodel.graphics.xobject.PDXObjectImage  - masking getRGBImage returned NULL
93215 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_AMEP.S116699/svg/images/fulltext.p1.i3.png
93244 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
93244 [main] WARN  org.apache.pdfbox.pdmodel.graphics.xobject.PDXObjectImage  - masking getRGBImage returned NULL
93244 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_AMEP.S116699/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 7 = 8 = 100208 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
100208 [main] WARN  org.apache.pdfbox.util.operator.pagedrawer.Invoke  - getRGBImage returned NULL
100300 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
100300 [main] WARN  org.apache.pdfbox.util.operator.pagedrawer.Invoke  - getRGBImage returned NULL
9 = 100637 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
100637 [main] WARN  org.apache.pdfbox.util.operator.pagedrawer.Invoke  - getRGBImage returned NULL
100782 [main] ERROR org.apache.pdfbox.pdmodel.graphics.xobject.PDPixelMap  - Something went wrong ... the pixelmap doesn't contain any data.
100782 [main] WARN  org.apache.pdfbox.util.operator.pagedrawer.Invoke  - getRGBImage returned NULL
10 = 11 = 
102600 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
102600 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_AMEP.S116699/svg/outputTop/fulltext
102602 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
102602 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_BCTT.S94617/fulltext.pdf to tilburg20170615/10.2147_BCTT.S94617/svg
1 = 104242 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
104242 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 109588 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_BCTT.S94617/svg/images/fulltext.p6.i1.png
7 = 111068 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_BCTT.S94617/svg/images/fulltext.p7.i1.png
8 = 
112395 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
112395 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_BCTT.S94617/svg/outputTop/fulltext
112395 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
112395 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_NDT.S125367/fulltext.pdf to tilburg20170615/10.2147_NDT.S125367/svg
1 = 113690 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
113690 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
114079 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p1.i1.png
114149 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p1.i2.png
114232 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p1.i3.png
114270 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 7 = 8 = 123046 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p8.i1.png
123205 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p8.i2.png
123327 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p8.i3.png
9 = 123585 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p9.i1.png
123699 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p9.i2.png
123834 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p9.i3.png
10 = 11 = 124775 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p11.i1.png
124804 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p11.i2.png
124947 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p11.i3.png
125005 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p11.i4.png
125110 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p11.i5.png
12 = 13 = 14 = 15 = 127615 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p15.i1.png
127776 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S125367/svg/images/fulltext.p15.i2.png
16 = 
128499 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
128507 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_NDT.S125367/svg/outputTop/fulltext
.128508 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
128509 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_NDT.S126356/fulltext.pdf to tilburg20170615/10.2147_NDT.S126356/svg
1 = 129786 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
129787 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
129946 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S126356/svg/images/fulltext.p1.i1.png
130036 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S126356/svg/images/fulltext.p1.i2.png
130113 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S126356/svg/images/fulltext.p1.i3.png
130180 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S126356/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 7 = 135822 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_NDT.S126356/svg/images/fulltext.p7.i1.png
8 = 9 = 
138022 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
138022 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_NDT.S126356/svg/outputTop/fulltext
138022 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
138023 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S101858/fulltext.pdf to tilburg20170615/10.2147_OTT.S101858/svg
1 = 139528 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
139528 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
139761 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p1.i1.png
139813 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p1.i2.png
139870 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p1.i3.png
139909 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 141548 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p4.i1.png
5 = 141856 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p5.i1.png
142070 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p5.i2.png
6 = 142530 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p6.i1.png
142758 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p6.i2.png
7 = 143149 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p7.i1.png
8 = 143770 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p8.i1.png
143816 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p8.i2.png
143843 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p8.i3.png
9 = 144740 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i1.png
144761 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i2.png
144785 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i3.png
144822 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i4.png
144861 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i5.png
145018 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i6.png
145144 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i7.png
145164 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i8.png
145188 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S101858/svg/images/fulltext.p9.i9.png
10 = 11 = 12 = 
148675 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
148675 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S101858/svg/outputTop/fulltext
148675 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
148675 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S104775/fulltext.pdf to tilburg20170615/10.2147_OTT.S104775/svg
1 = 150117 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
150117 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
150285 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p1.i1.png
150377 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p1.i2.png
150447 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p1.i3.png
150479 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 7 = 154541 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p7.i1.png
8 = 155667 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p8.i1.png
9 = 156548 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p9.i1.png
156560 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p9.i2.png
156681 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p9.i3.png
156742 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p9.i4.png
10 = 11 = 12 = 158076 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p12.i1.png
158194 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p12.i2.png
13 = 158608 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p13.i1.png
158759 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p13.i2.png
158797 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p13.i3.png
158829 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S104775/svg/images/fulltext.p13.i4.png

158914 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
158914 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S104775/svg/outputTop/fulltext
158915 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
158915 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S106345/fulltext.pdf to tilburg20170615/10.2147_OTT.S106345/svg
1 = 160091 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
160091 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
160796 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p1.i1.png
160866 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p1.i2.png
160930 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p1.i3.png
160969 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 162983 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p4.i1.png
5 = 163478 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p5.i1.png
163745 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p5.i2.png
6 = 164142 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p6.i1.png
164265 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p6.i2.png
164391 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p6.i3.png
164529 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p6.i4.png
164663 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p6.i5.png
7 = 164980 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p7.i1.png
165153 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p7.i2.png
165156 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S106345/svg/images/fulltext.p7.i3.png
8 = 9 = 10 = 
167265 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
167266 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S106345/svg/outputTop/fulltext
167267 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
167267 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S107595/fulltext.pdf to tilburg20170615/10.2147_OTT.S107595/svg
1 = 168478 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
168478 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
168786 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p1.i1.png
168838 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p1.i2.png
168892 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p1.i3.png
168941 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 170873 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p4.i1.png
171422 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p4.i2.png
5 = 172252 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p5.i1.png
6 = 172776 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p6.i1.png
172851 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p6.i2.png
174079 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p6.i3.png
7 = 174503 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p7.i1.png
174559 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p7.i2.png
174815 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S107595/svg/images/fulltext.p7.i3.png
8 = 9 = 
176059 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
176059 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S107595/svg/outputTop/fulltext
176060 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
176060 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S109540/fulltext.pdf to tilburg20170615/10.2147_OTT.S109540/svg
1 = 177178 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
177178 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
177301 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p1.i1.png
177340 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p1.i2.png
177405 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p1.i3.png
177435 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 179876 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p5.i1.png
6 = 180354 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p6.i1.png
180414 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p6.i2.png
180489 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p6.i3.png
180548 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p6.i4.png
7 = 181163 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p7.i1.png
181593 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S109540/svg/images/fulltext.p7.i2.png
8 = 9 = 10 = 
183708 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
183708 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S109540/svg/outputTop/fulltext
183709 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
183709 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S118481/fulltext.pdf to tilburg20170615/10.2147_OTT.S118481/svg
1 = 184870 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
184870 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
185104 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p1.i1.png
185144 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p1.i2.png
185212 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p1.i3.png
185242 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 188632 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p6.i1.png
189023 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p6.i2.png
7 = 189603 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p7.i1.png
189777 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p7.i2.png
189842 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p7.i3.png
8 = 189984 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S118481/svg/images/fulltext.p8.i1.png
9 = 
191288 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
191288 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S118481/svg/outputTop/fulltext
191289 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
191293 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S122774/fulltext.pdf to tilburg20170615/10.2147_OTT.S122774/svg
1 = 192374 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
192374 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
192579 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p1.i1.png
192620 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p1.i2.png
192683 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p1.i3.png
192714 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 195361 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p6.i1.png
7 = 196156 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p7.i1.png
196282 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S122774/svg/images/fulltext.p7.i2.png
8 = 9 = 10 = 
198227 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
198227 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S122774/svg/outputTop/fulltext
198229 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
198229 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S124417/fulltext.pdf to tilburg20170615/10.2147_OTT.S124417/svg
1 = 199694 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
199694 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
199821 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p1.i1.png
199880 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p1.i2.png
199927 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p1.i3.png
199956 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 201744 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p4.i1.png
5 = 201969 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p5.i1.png
202129 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p5.i2.png
6 = 202616 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p6.i1.png
202774 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p6.i2.png
7 = 203232 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p7.i1.png
203426 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S124417/svg/images/fulltext.p7.i2.png
8 = 9 = 10 = 11 = 
205853 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
205853 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S124417/svg/outputTop/fulltext
205854 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
205854 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S94348/fulltext.pdf to tilburg20170615/10.2147_OTT.S94348/svg
1 = 207015 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
207024 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 7 = 211310 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i1.png
212639 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i2.png
212741 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i3.png
212849 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i4.png
212858 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i5.png
212866 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p7.i6.png
8 = 213221 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p8.i1.png
213312 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p8.i2.png
213445 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S94348/svg/images/fulltext.p8.i3.png
9 = 10 = 11 = 
215282 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
215282 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S94348/svg/outputTop/fulltext
.215283 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
215283 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S95258/fulltext.pdf to tilburg20170615/10.2147_OTT.S95258/svg
1 = 216398 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
216407 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 7 = 8 = 220614 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p8.i1.png
221017 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p8.i2.png
9 = 222121 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p9.i1.png
10 = 222736 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p10.i1.png
222878 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p10.i2.png
223038 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S95258/svg/images/fulltext.p10.i3.png
11 = 12 = 
224397 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
224397 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S95258/svg/outputTop/fulltext
224414 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
224415 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S97436/fulltext.pdf to tilburg20170615/10.2147_OTT.S97436/svg
1 = 225581 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
225581 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 228967 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p5.i1.png
229138 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p5.i2.png
6 = 229508 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p6.i1.png
229547 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p6.i2.png
229604 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p6.i3.png
229648 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p6.i4.png
7 = 230348 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p7.i1.png
230509 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p7.i2.png
8 = 230938 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p8.i1.png
231150 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p8.i2.png
231657 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p8.i3.png
9 = 231825 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p9.i1.png
231980 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p9.i2.png
10 = 11 = 12 = 13 = 234351 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p13.i1.png
234784 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S97436/svg/images/fulltext.p13.i2.png
14 = 
234987 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
234987 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S97436/svg/outputTop/fulltext
234988 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
234988 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S98923/fulltext.pdf to tilburg20170615/10.2147_OTT.S98923/svg
1 = 236130 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
236130 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
236332 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p1.i1.png
236375 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p1.i2.png
236436 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p1.i3.png
236466 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 5 = 6 = 239389 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p6.i1.png
7 = 240118 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S98923/svg/images/fulltext.p7.i1.png
8 = 9 = 
241573 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
241574 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S98923/svg/outputTop/fulltext
241575 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
241580 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.2147_OTT.S99713/fulltext.pdf to tilburg20170615/10.2147_OTT.S99713/svg
1 = 242708 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
242708 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 5 = 6 = 7 = 8 = 247421 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p8.i1.png
247877 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p8.i2.png
9 = 248392 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p9.i1.png
10 = 11 = 249664 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p11.i1.png
249833 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p11.i2.png
250143 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p11.i3.png
250144 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.2147_OTT.S99713/svg/images/fulltext.p11.i4.png
12 = 13 = 
252216 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
252216 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.2147_OTT.S99713/svg/outputTop/fulltext
252223 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
252224 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.3349_ymj.2016.57.5.1260/fulltext.pdf to tilburg20170615/10.3349_ymj.2016.57.5.1260/svg
1 = 253897 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
253897 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: ri
253903 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
254842 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p1.i1.png
254892 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BX
254892 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EX
254903 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p1.i2.png
2 = 3 = 4 = 5 = 6 = 259135 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p6.i1.png
259144 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p6.i2.png
7 = 259512 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p7.i1.png
8 = 259860 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p8.i1.png
260018 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p8.i2.png
9 = 261511 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/images/fulltext.p9.i1.png
10 = 11 = 
263337 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
263337 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.3349_ymj.2016.57.5.1260/svg/outputTop/fulltext
263358 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
263358 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.3390_ijerph13050458/fulltext.pdf to tilburg20170615/10.3390_ijerph13050458/svg
1 = 268133 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p1.i1.png
268146 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p1.i2.png
268163 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p1.i3.png
268171 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p1.i4.png
2 = 3 = 4 = 271439 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p4.i1.png
5 = 6 = 7 = 272902 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: i
8 = 9 = 10 = 11 = 12 = 13 = 277201 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p13.i1.png
277378 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p13.i2.png
277511 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p13.i3.png
14 = 277723 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p14.i1.png
277854 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p14.i2.png
278010 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p14.i3.png
278142 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p14.i4.png
15 = 278377 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p15.i1.png
278510 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p15.i2.png
16 = 17 = 280951 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p17.i1.png
18 = 281386 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p18.i1.png
281582 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p18.i2.png
281715 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p18.i3.png
19 = 281910 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p19.i1.png
282072 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p19.i2.png
282244 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p19.i3.png
282379 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p19.i4.png
20 = 282572 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p20.i1.png
282707 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p20.i2.png
21 = 22 = 23 = 24 = 285436 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3390_ijerph13050458/svg/images/fulltext.p24.i1.png

285491 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
285491 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.3390_ijerph13050458/svg/outputTop/fulltext
285493 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
285493 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.3961_jpmph.16.037/fulltext.pdf to tilburg20170615/10.3961_jpmph.16.037/svg
1 = 286696 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
286696 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: ri
286711 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
287284 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3961_jpmph.16.037/svg/images/fulltext.p1.i1.png
2 = 3 = 4 = 5 = 6 = 7 = 8 = 9 = 293725 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3961_jpmph.16.037/svg/images/fulltext.p9.i1.png
293752 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3961_jpmph.16.037/svg/images/fulltext.p9.i2.png
293882 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3961_jpmph.16.037/svg/images/fulltext.p9.i3.png
10 = 294606 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.3961_jpmph.16.037/svg/images/fulltext.p10.i1.png
11 = 12 = 13 = 14 = 15 = 
297697 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
297697 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.3961_jpmph.16.037/svg/outputTop/fulltext
297698 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
297701 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.5114_aoms.2016.61916/fulltext.pdf to tilburg20170615/10.5114_aoms.2016.61916/svg
1 = 298862 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.5114_aoms.2016.61916/svg/images/fulltext.p1.i1.png
298943 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BDC
298944 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: EMC
2 = 3 = 4 = 300729 [main] INFO  org.apache.pdfbox.util.PDFStreamEngine  - unsupported/disabled operation: BMC
5 = 6 = 7 = 8 = 
303168 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
303168 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.5114_aoms.2016.61916/svg/outputTop/fulltext
303177 [main] DEBUG org.xmlcml.norma.NormaTransformer  - outputDir: tilburg20170615
303177 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - running tilburg20170615/10.5812_ircmj.40061/fulltext.pdf to tilburg20170615/10.5812_ircmj.40061/svg
1 = 2 = 3 = 4 = 5 = 6 = 307012 [main] DEBUG org.xmlcml.pdf2svg.PDFPage2SVGConverter  - imageFile tilburg20170615/10.5812_ircmj.40061/svg/images/fulltext.p6.i1.png
7 = 8 = 9 = 10 = 11 = 12 = 13 = 
312721 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - *** created SVG
312721 [main] DEBUG org.xmlcml.svg2xml.pdf.PDFAnalyzer  - Skipped Output: tilburg20170615/10.5812_ircmj.40061/svg/outputTop/fulltext
$ tree tilburg20170615/
tilburg20170615/
├── 10.1186_s12885-016-2685-3
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           └── fulltext.p8.i1.png
├── 10.1186_s12889-016-3083-0
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           └── fulltext.p7.i1.png
├── 10.1186_s13027-016-0058-9
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           └── fulltext.p7.i1.png
├── 10.1186_s40064-016-3064-x
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p1.i5.png
│           ├── fulltext.p1.i6.png
│           ├── fulltext.p1.i7.png
│           ├── fulltext.p1.i8.png
│           ├── fulltext.p1.i9.png
│           └── fulltext.p9.i1.png
├── 10.1515_med-2016-0052
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       └── images
│           └── fulltext.p1.i1.png
├── 10.1515_med-2016-0099
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p3.i1.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p4.i2.png
│           ├── fulltext.p4.i3.png
│           ├── fulltext.p4.i4.png
│           ├── fulltext.p4.i5.png
│           ├── fulltext.p4.i6.png
│           ├── fulltext.p4.i7.png
│           ├── fulltext.p4.i8.png
│           ├── fulltext.p5.i10.png
│           ├── fulltext.p5.i11.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p5.i3.png
│           ├── fulltext.p5.i4.png
│           ├── fulltext.p5.i5.png
│           ├── fulltext.p5.i6.png
│           ├── fulltext.p5.i7.png
│           ├── fulltext.p5.i8.png
│           └── fulltext.p5.i9.png
├── 10.1590_S1518-8787.2016050006236
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── fulltext-page9.svg
├── 10.21053_ceo.2016.9.1.1
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p4.i1.png
│           └── fulltext.p5.i1.png
├── 10.2147_AMEP.S116699
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           └── fulltext.p1.i4.png
├── 10.2147_BCTT.S94617
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── images
│           ├── fulltext.p6.i1.png
│           └── fulltext.p7.i1.png
├── 10.2147_NDT.S125367
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p11.i1.png
│           ├── fulltext.p11.i2.png
│           ├── fulltext.p11.i3.png
│           ├── fulltext.p11.i4.png
│           ├── fulltext.p11.i5.png
│           ├── fulltext.p15.i1.png
│           ├── fulltext.p15.i2.png
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           ├── fulltext.p8.i3.png
│           ├── fulltext.p9.i1.png
│           ├── fulltext.p9.i2.png
│           └── fulltext.p9.i3.png
├── 10.2147_NDT.S126356
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           └── fulltext.p7.i1.png
├── 10.2147_OTT.S101858
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           ├── fulltext.p8.i3.png
│           ├── fulltext.p9.i1.png
│           ├── fulltext.p9.i2.png
│           ├── fulltext.p9.i3.png
│           ├── fulltext.p9.i4.png
│           ├── fulltext.p9.i5.png
│           ├── fulltext.p9.i6.png
│           ├── fulltext.p9.i7.png
│           ├── fulltext.p9.i8.png
│           └── fulltext.p9.i9.png
├── 10.2147_OTT.S104775
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p12.i1.png
│           ├── fulltext.p12.i2.png
│           ├── fulltext.p13.i1.png
│           ├── fulltext.p13.i2.png
│           ├── fulltext.p13.i3.png
│           ├── fulltext.p13.i4.png
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p9.i1.png
│           ├── fulltext.p9.i2.png
│           ├── fulltext.p9.i3.png
│           └── fulltext.p9.i4.png
├── 10.2147_OTT.S106345
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p6.i3.png
│           ├── fulltext.p6.i4.png
│           ├── fulltext.p6.i5.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           └── fulltext.p7.i3.png
├── 10.2147_OTT.S107595
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p4.i2.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p6.i3.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           └── fulltext.p7.i3.png
├── 10.2147_OTT.S109540
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p6.i3.png
│           ├── fulltext.p6.i4.png
│           ├── fulltext.p7.i1.png
│           └── fulltext.p7.i2.png
├── 10.2147_OTT.S118481
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           ├── fulltext.p7.i3.png
│           └── fulltext.p8.i1.png
├── 10.2147_OTT.S122774
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p7.i1.png
│           └── fulltext.p7.i2.png
├── 10.2147_OTT.S124417
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p4.i1.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p7.i1.png
│           └── fulltext.p7.i2.png
├── 10.2147_OTT.S94348
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           ├── fulltext.p7.i3.png
│           ├── fulltext.p7.i4.png
│           ├── fulltext.p7.i5.png
│           ├── fulltext.p7.i6.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           └── fulltext.p8.i3.png
├── 10.2147_OTT.S95258
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p10.i1.png
│           ├── fulltext.p10.i2.png
│           ├── fulltext.p10.i3.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           └── fulltext.p9.i1.png
├── 10.2147_OTT.S97436
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p13.i1.png
│           ├── fulltext.p13.i2.png
│           ├── fulltext.p5.i1.png
│           ├── fulltext.p5.i2.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p6.i3.png
│           ├── fulltext.p6.i4.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p7.i2.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           ├── fulltext.p8.i3.png
│           ├── fulltext.p9.i1.png
│           └── fulltext.p9.i2.png
├── 10.2147_OTT.S98923
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p6.i1.png
│           └── fulltext.p7.i1.png
├── 10.2147_OTT.S99713
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p11.i1.png
│           ├── fulltext.p11.i2.png
│           ├── fulltext.p11.i3.png
│           ├── fulltext.p11.i4.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           └── fulltext.p9.i1.png
├── 10.3349_ymj.2016.57.5.1260
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p6.i1.png
│           ├── fulltext.p6.i2.png
│           ├── fulltext.p7.i1.png
│           ├── fulltext.p8.i1.png
│           ├── fulltext.p8.i2.png
│           └── fulltext.p9.i1.png
├── 10.3390_ijerph13050458
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page16.svg
│       ├── fulltext-page17.svg
│       ├── fulltext-page18.svg
│       ├── fulltext-page19.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page20.svg
│       ├── fulltext-page21.svg
│       ├── fulltext-page22.svg
│       ├── fulltext-page23.svg
│       ├── fulltext-page24.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p13.i1.png
│           ├── fulltext.p13.i2.png
│           ├── fulltext.p13.i3.png
│           ├── fulltext.p14.i1.png
│           ├── fulltext.p14.i2.png
│           ├── fulltext.p14.i3.png
│           ├── fulltext.p14.i4.png
│           ├── fulltext.p15.i1.png
│           ├── fulltext.p15.i2.png
│           ├── fulltext.p17.i1.png
│           ├── fulltext.p18.i1.png
│           ├── fulltext.p18.i2.png
│           ├── fulltext.p18.i3.png
│           ├── fulltext.p19.i1.png
│           ├── fulltext.p19.i2.png
│           ├── fulltext.p19.i3.png
│           ├── fulltext.p19.i4.png
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p1.i2.png
│           ├── fulltext.p1.i3.png
│           ├── fulltext.p1.i4.png
│           ├── fulltext.p20.i1.png
│           ├── fulltext.p20.i2.png
│           ├── fulltext.p24.i1.png
│           └── fulltext.p4.i1.png
├── 10.3961_jpmph.16.037
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page10.svg
│       ├── fulltext-page11.svg
│       ├── fulltext-page12.svg
│       ├── fulltext-page13.svg
│       ├── fulltext-page14.svg
│       ├── fulltext-page15.svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       ├── fulltext-page9.svg
│       └── images
│           ├── fulltext.p10.i1.png
│           ├── fulltext.p1.i1.png
│           ├── fulltext.p9.i1.png
│           ├── fulltext.p9.i2.png
│           └── fulltext.p9.i3.png
├── 10.5114_aoms.2016.61916
│   ├── fulltext.pdf
│   └── svg
│       ├── fulltext-page1.svg
│       ├── fulltext-page2.svg
│       ├── fulltext-page3.svg
│       ├── fulltext-page4.svg
│       ├── fulltext-page5.svg
│       ├── fulltext-page6.svg
│       ├── fulltext-page7.svg
│       ├── fulltext-page8.svg
│       └── images
│           └── fulltext.p1.i1.png
└── 10.5812_ircmj.40061
    ├── fulltext.pdf
    └── svg
        ├── fulltext-page10.svg
        ├── fulltext-page11.svg
        ├── fulltext-page12.svg
        ├── fulltext-page13.svg
        ├── fulltext-page1.svg
        ├── fulltext-page2.svg
        ├── fulltext-page3.svg
        ├── fulltext-page4.svg
        ├── fulltext-page5.svg
        ├── fulltext-page6.svg
        ├── fulltext-page7.svg
        ├── fulltext-page8.svg
        ├── fulltext-page9.svg
        └── images
            └── fulltext.p6.i1.png

89 directories, 613 files
$
$ # OK, it's 7pm. That's more than enough for today!
```
