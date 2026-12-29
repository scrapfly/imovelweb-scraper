<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-imovelweb"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Imovelweb Scraper for Python. Property listings in Brazil." width="100%">
  </picture></a>
</p>

# Imovelweb Scraper for Python

Give `scrape_search` a location in Brazil. Use `scrape_properties` to read individual listings from their URLs.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-imovelweb) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/imovelweb-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [imovelweb.py](imovelweb.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | None | `location`, `property_type`, `for_sale`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"location": "LOCATION", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "object",
  "properties": {
    "total_properties": {"type": "integer"},
    "total_pages": {"type": "integer"},
    "search_properties": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "url": {"type": "string"},
          "title": {"type": ["string", "null"]},
          "price": {"type": ["string", "null"]},
          "area": {"type": ["string", "null"]},
          "bedrooms": {"type": ["string", "null"]},
          "bathrooms": {"type": ["string", "null"]},
          "thumbnail": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · url, title, price, images</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "price": {"type": ["number", "null"]},
      "images": {"type": "array", "items": {"type": "string"}}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/imovelweb-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
