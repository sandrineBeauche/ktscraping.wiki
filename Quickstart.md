To start using ktscraping:
> 1. add ktscraping as dependency
> 2. write your data domain
> 3. write your spider that contains your scraping logic
> 4. assemble a crawler with your spider and other scraping modules
> 5. launch the crawler

## add ktscraping dependency

First, add the ktscraping dependencie to your dependencies section of your build.gradle.

```kotlin
repositories{
    maven {
        url = uri("https://maven.pkg.github.com/sandrineBeauche/ktscraping")
        credentials {
            username = "sandrineBeauche"
            password = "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"
        }
    }
}

dependencies {
    implementation("org.sbm4j:ktscraping:1.0-SNAPSHOT")
}
```

As your generated data should be serializable to json with kotlinx serialization module, add this plugin and dependencie to your build.gradle.

```kotlin
plugins{
    kotlin("jvm") version "2.1.20"
    kotlin("plugin.serialization") version "2.1.20"
}

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.0")
}
```

The version of the plugin serialization should be the same as your kotlin plugin. So you can adapt the version of the serialization to your project.

## write your data domain

First of all, you should design your data domain, that's it the object you want to extract and export.

```kotlin
@Serializable
data class BoardgameEvent(
    val title: String,
    val url: String,
): Data() {
    override fun clone(): Data {
        return this.copy()
    }
}
```

## write your scraping logic

Now it's time to write your scraping logic by creating class that extends AbstractSpider, and implments the performScraping method. The scraping logic has 3 phases:
> 1. sends a request to the downloader and receive the response
> 2. extract data from the response
> 3. send extracted data to the exporter

### sends the request and receives the response

```kotlin
val request = Request(this, "http://www.meeple-breton.fr/2025/01/tous-les-festivals-de-2025.html")
val response = sendSync(request, subScope)
val html = response.contents["payload"] as String
```

Here we create a request and send it with the sendSync method. `this` represents the spider as the sender of the request, and `subScope` is given by the method performScraping to indicate in which coroutine scope the spider sends the request and waits for the response. 

For a request for a simple html page, the content of the response is contained in `contents` with the key "payload".

### extracts data

```kotlin
val results = htmlDocument(html) {
    div("#main") {
        val links = findFirst("div.entry-content"){ eachLink }
        links.map { (title, url) -> BoardgameEvent(title, url) }
    }
}
```

Here we extract the data with the [skrape.it library](https://github.com/skrapeit/skrape.it), that is available out of the box. But you can also use your favorite library!

### send extracted data

```kotlin
results.forEach { task.sendData(it, "site") }
```

This is the final version of our spider:

```kotlin
class FirstExampleSpider(name: String
) : AbstractSpider(name) {
    override suspend fun performScraping(subScope: CoroutineScope) {
        task("FetchData", taskMessage = "Fetch event data", slotMode = SlotMode.PROGRESS_BAR_UNDEFINED){ task ->
            //sends the initial request and get the response
            val request = Request(this, "http://www.meeple-breton.fr/2025/01/tous-les-festivals-de-2025.html")
            val response = sendSync(request, subScope)
            val html = response.contents["payload"] as String

            //extracts data from the response
            val results = htmlDocument(html) {
                div("#main") {
                    val links = findFirst("div.entry-content"){ eachLink }
                    links.map { (title, url) -> BoardgameEvent(title, url) }
                }
            }

            //sends data to the exporter
            results.forEach { task.sendData(it, "site") }
        }
    }
}
```

## assemble the crawler

Now we assemble the crawler, by using a simple HTTP downloader, and a pipeline that transforms the data domain objects to JSON. Finally we export these JSON to stdout.

```kotlin
fun buildCrawler(): Crawler{
    return crawler("Crawler", {name -> defaultDIModule(name) }){
        spiderBranch {
            spider<FirstExampleSpider>("FirstExampleSpider")
        }
        downloaderBranch {
            downloader<HttpClientDownloader>()
        }
        pipelineBranch {
            pipeline<JSONPipeline>{ accumulate = true }
            exporter<StdOutExporter>()
        }
    }
}
```

