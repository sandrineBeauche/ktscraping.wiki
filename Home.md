Welcome to the ktscraping wiki!

**ktscraping: the sophisticated web scraping made easy!**

Ktscraping is a library for scraping data efficiently and easily. Ktscraping offers an architecture that allows separation of concern principles for data web scraping. Reuse, assemble some scraping modules (cache, autothrottle, image downloading, export to json or to database, ...) and care only about scraping logic.  

[[/images/ktscraping_architecture.svg|architecture]]

* **scraping logic**: this is where you generates requests, and extract data from received responses. Extracted data can generate new requests or data item to be exported.
* **Downloading logic**: this is where the requests are processed, and then the downloader returns a response.
* **Exporting logic**: this is where the item from extracted data are exported   