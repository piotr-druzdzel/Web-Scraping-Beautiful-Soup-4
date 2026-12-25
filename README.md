# Web scraping with Requests and Beautiful Soup

**Two practice sites turned into two tidy tables: 1,000 books with category, price and rating, and 100 quotes with author and tags.**

![Left: the ten largest book categories. Middle: price against stars, no relation. Right: the most quoted authors.](images/scraped-data.png)

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 260, "minNodeWidth": 50, "rankSpacing": 30, "nodeSpacing": 30, "diagramPadding": 10}}}%%
flowchart LR
    A["Home page<br/>50 categories"] --> B["Follow the links<br/>page by page"]
    B --> C["Beautiful Soup<br/>title, price, stars"]
    C --> D["pandas table"]
    D --> E{"1,000 books,<br/>as the site says?"}
    E -->|yes| F["Analysis"]
    E -->|no| G["Stop with<br/>an error"]
    F & G ~~~ pad["...................."]:::pad
    classDef pad fill:none,stroke:none,color:transparent
```

## What it shows

- **Follow the links, do not guess the pages.** The scraper goes to the "next" link until there is none, so it needs no hard-coded page count.
- **Check the result against the source.** The site says it lists 1,000 books; the notebook stops if it did not collect exactly that many.
- **The data tell you when they are made up.** Price and rating are unrelated (correlation +0.03), and prices spread evenly from £10 to £60. The site confirms it: "Prices and ratings here were randomly assigned and have no real meaning."

The code is in [Webscraping.ipynb](Webscraping.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The pages are [books.toscrape.com](https://books.toscrape.com/) and [quotes.toscrape.com](https://quotes.toscrape.com/), sandboxes made for practising web scraping.
