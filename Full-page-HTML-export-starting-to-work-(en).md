Current version of PDFTableToHtml in Courseminer is working, at least for some files.

One example is [this document](https://github.com/andrescg2sj/Courseminer/blob/master/res/CEPI-1-1.pdf).

It can be tested with the following command:

```
java -cp target/crminer-app-1.0-SNAPSHOT-jar-with-dependencies.jar org.sj.punidos.crminer.PDFTableToHTML res/CEPI-1-1.pdf -o test.htm
```
This exports the three tables in that PDF to a file named `test.htm´.

