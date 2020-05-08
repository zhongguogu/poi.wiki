```
Exception in thread "main" java.lang.NoSuchMethodError: org.apache.xmlbeans.XmlOptions.setEntityExpansionLimit(I)Lorg/apache/xmlbeans/XmlOptions;
	at org.apache.poi.ooxml.POIXMLTypeLoader.<clinit>(POIXMLTypeLoader.java:43)
	at org.apache.poi.xwpf.usermodel.XWPFDocument.onDocumentRead(XWPFDocument.java:178)
	at org.apache.poi.ooxml.POIXMLDocument.load(POIXMLDocument.java:184)
	at org.apache.poi.xwpf.usermodel.XWPFDocument.<init>(XWPFDocument.java:145)
	at com.datayes.word.converter.utils.ParseWordUtils.parseAllTables(ParseWordUtils.java:39)
	at com.datayes.word.converter.utils.ParseWordUtils.main(ParseWordUtils.java:494)

Process finished with exit code 1
```
```
参考 https://stackoverflow.com/questions/11212652/runtime-error-in-java-with-apache-poi

java.lang.NoSuchMethodError: org.apache.xmlbeans.XmlOptions.setSaveAggressiveNamespaces()Lorg/apache/xmlbeans/XmlOptions;
```
```
This statement says that you have mismatch(incompatible) of jars. Make sure you have supported version of jars.
```