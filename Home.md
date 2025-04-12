Welcome to the ktscraping wiki!

**ktscraping: the sophisticated web scraping made easy!**

Ktscraping is a library for scraping data efficiently and easily. Ktscraping offers an architecture that allows separation of concern principles for data web scraping. Reuse, assemble some scraping modules (cache, autothrottle, image downloading, export to json or to database, ...) and care only about scraping logic.  

[[/images/ktscraping_architecture.svg|architecture]]

* **scraping logic**: this is where you generate requests, and extract data from received corresponding responses. Extracted data allow to generate new others requests or data item to be exported.
* **Downloading logic**: this is where the requests are processed, and it results a response.
* **Exporting logic**: this is where the item from extracted data are exported   

Each middleware are reusable modules that modifies the scraping logic, the downloading logic and the exporter logic.

The scraping process is as as follows: <br />
1. The spider generates the first request and sends it to the downlader via the spider middlewares, the engine and the downloader middlewares
3. The downloader processes the request, returns a response to the spider via the downloader middlewares, the engine and the spider middlewares
5. Spider parses the response to generate data item to be exported or other requests to be processed by the downloader like the first request. The spider sends the generated data item to the exporter via the spider middlewares, the engine and the pipelines.
7. Finally, the exporter exports the data item