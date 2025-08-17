# Crawl4AI Architecture

The Crawl4AI project is a sophisticated, asynchronous web crawling and scraping library built with a highly modular and extensible design. Its architecture is layered to effectively separate concerns, allowing for a high degree of flexibility and control.

At its core, the system is designed around an asynchronous pipeline that takes a URL and a set of configurations, and produces clean, structured data, primarily in LLM-friendly Markdown and JSON formats.

## Architectural Layers

The architecture can be broken down into the following key layers:

### 1. Orchestration Layer (`AsyncWebCrawler`)

This is the central class and the main entry point for users. The `AsyncWebCrawler` class manages the entire crawling lifecycle and orchestrates the different components. Its key responsibilities include:

-   **Lifecycle Management:** Handling the startup and shutdown of the underlying browser instance (`start()`, `close()`). It's designed to be used as an async context manager (`async with`).
-   **Execution Flow:** It contains the main methods for initiating crawls:
    -   `arun()`: Processes a single URL. This method coordinates caching, fetching, and processing for one target.
    -   `arun_many()`: Processes multiple URLs concurrently, using the Concurrency Layer to manage the tasks.
-   **Component Integration:** It initializes and integrates the various strategies and managers (like the cache manager) that are used during the crawl.

### 2. Configuration Layer (`BrowserConfig`, `CrawlerRunConfig`)

This layer provides a clean, type-safe way for users to define *how* a crawl should be performed. It uses Pydantic models to ensure that configurations are valid.

-   **`BrowserConfig`**: Defines global, browser-level settings that are typically set once per `AsyncWebCrawler` instance. This includes settings like `headless` mode, user agent, proxy configurations, and browser type (`playwright`, `undetected`).
-   **`CrawlerRunConfig`**: Defines settings for a specific crawl job. This is where the power and flexibility of Crawl4AI becomes apparent. A `CrawlerRunConfig` object specifies everything from the caching policy to the chain of processing strategies to use. This allows users to apply different rules and strategies to different URLs, even within the same `arun_many` batch call.

### 3. Execution Strategy Layer (`AsyncCrawlerStrategy`)

This layer abstracts the actual web interaction, i.e., how a web page is fetched. It's a prime example of the **Strategy Pattern**.

-   The default implementation is `AsyncPlaywrightCrawlerStrategy`, which uses the Playwright library to control a headless browser.
-   This layer is responsible for navigating to a URL, waiting for page loads, executing JavaScript, taking screenshots, and returning the raw page content (HTML, etc.).
-   Because it's a strategy, it can be swapped out. For example, the `UndetectedAdapter` uses a modified browser to help bypass anti-bot measures.

### 4. Content Processing Pipeline (Strategies)

Once the raw HTML is fetched by the Execution Strategy Layer, it's passed through a pipeline of configurable processing strategies. Each stage of the pipeline refines the data further. This pipeline is defined in the `CrawlerRunConfig`.

1.  **Scraping (`ScrapingStrategy`)**: The first step is to clean the raw HTML. This strategy removes boilerplate content (like ads, navbars), scripts, and styles, aiming to isolate the main content of the page.
2.  **Markdown Generation (`MarkdownGenerationStrategy`)**: This strategy takes the cleaned HTML and converts it into structured, LLM-friendly Markdown. It intelligently handles headings, lists, tables, and code blocks.
3.  **Table Extraction (`TableExtractionStrategy`)**: A specialized strategy that focuses on finding and extracting data from HTML `<table>` elements. It can even use LLMs to intelligently chunk and process very large tables.
4.  **Structured Data Extraction (`ExtractionStrategy`)**: This is a powerful and flexible stage for extracting specific, structured data (JSON) from the content. It supports multiple methods:
    -   CSS Selectors or XPath for rule-based extraction.
    -   Regular Expressions.
    -   Cosine Similarity to find content semantically similar to a query.
    -   **LLM-based Extraction**: Sending the content (or a chunk of it) to a Large Language Model with a desired Pydantic schema, asking it to populate the schema from the text.

### 5. Concurrency Layer (`BaseDispatcher`)

This layer is responsible for efficiently managing the concurrent execution of multiple crawl tasks in `arun_many`.

-   It uses a **Dispatcher** (e.g., `MemoryAdaptiveDispatcher`) to manage a pool of tasks.
-   It handles rate limiting to avoid overwhelming the target server, error handling for individual tasks, and resource management.
-   It supports both batch processing (returning all results at the end) and streaming (yielding results as they become available).

### 6. Persistence Layer (`async_db_manager`)

This layer handles the caching of crawl results.

-   It uses a local SQLite database by default to store the results of previous crawls, keyed by the URL.
-   When a crawl is requested, it first checks the cache. If a valid, non-expired result is found, it's returned immediately, saving significant time and network resources.
-   The caching behavior is highly configurable via the `cache_mode` in `CrawlerRunConfig`.

### 7. Specialized Features

On top of these layers, Crawl4AI has specialized components that provide advanced functionality:

-   **Deep Crawling (`DeepCrawlDecorator`)**: This is an implementation of the **Decorator Pattern**. It wraps the `arun` method. When a deep crawl is requested in the `CrawlerRunConfig`, this decorator intercepts the call. It runs the initial crawl, extracts new links from the result, and then recursively calls `arun` for those links, effectively turning the single-page crawler into a site-wide crawler.
-   **URL Discovery (`AsyncUrlSeeder`)**: A standalone utility for discovering URLs from a given domain. It can use sitemaps and the Common Crawl index to find a large number of relevant URLs, which can then be fed into `arun_many` for large-scale crawling.

This layered and strategy-based architecture makes Crawl4AI a powerful, flexible, and extensible tool for modern web data extraction.
