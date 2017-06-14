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
$ tree publicPaperspublicPapers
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