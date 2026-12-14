# urlgen

urlgen is a search utility to help make targeted searches faster. it will take in a search term and can provide encoded deeplinks to run the search within the given platform.

there are a number of _categories_ which adopted search engines have been paired against such as various network elements, email addresses, various cryptocurrencies and more.

## search engines

the file `urlgen.csv` is where all providers are added/configured. a simple example below;

| category | provider       | searchstring                         |
|----------|----------------|--------------------------------------|
| ip       | shodan.io      | `https://www.shodan.io/host/%s`        |
| domain   | virustotal.com | `https://www.virustotal.com/gui/domain/%s` |
| string   | google.com     | `https://www.google.com/search?q=%s`   |

- **provider:** vanity name for a search engine
- **searchstring:** the url used to construct a search query - noting the use of `%s` or `%b64` as search values (use the latter when base64 encoding is required)
- **category:** corresponding category. new categories require definition within `categoryColors` of `script.js`

### Manual provider

[UserSearch.com](https://usersearch.com/) opens the homepage for manual username, email and phone research; enter the query on the site. It brings public and premium data into one platform. Some username searches need no account; full access requires an account, and premium data is paid.

## contributing

contributions are welcome.

if you want to add a new provider, open an issue or follow the below;

1. fork this repo
2. make your changes in the `urlgen.csv` file
3. submit a pull request

note: avoid making changes to the `docs/urlgen.json` file - it is automatically generated based upon the CSV by a GitHub Actions runner

---
