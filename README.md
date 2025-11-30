![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/house-sigma.png)

👋 Welcome to the Housesigma.com Scraper, an actor designed to help you gather real estate listings from HouseSigma.com! With this actor, you can easily search for property listings based on location, property type, price range.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-dUdraOcpLbm3a60kp-KTsxhvFTVz-images-5.jpeg" alt="Housesigma.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/housesigma" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.14` |
| **Last Update** | Nov 30, 2025 |

---



The housesigma.com Scraper is a web scraping tool designed to extract real estate listing data from housesigma.com This actor helps buyers, investors, and analysts collect detailed property information such as listing status, pricing, location, and community data.

## Use Cases

Here are some typical scenarios in which the housesigma.com Scraper can be useful:

- **Home buyers** can use the scraper to monitor available properties in specific areas and price ranges.
- **Real estate investors** can track market trends, analyze sold history, and make informed decisions.
- **Data analysts** can extract historical and real-time property data for analysis housing market.
- **Developers** can use the scraper to integrate real estate data into dashboards, CRMs, or custom applications.

---

## ⚠️ Important: Extracting Data from Watched Areas Requires Authentication

Access to watched areas (polygons) is restricted to authenticated users. Each area is identified by a `polygonId`, which is essential for the scraping process. Therefore, user cookies are required.

> Here is how you can integrate your cookies:
>
> 1. Install the [**Cookie-Editor** Chrome extension](https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm?pli=1).
> 2. Go to [House Sigma Website](https://housesigma.com/).
> 3. Login to your account
> 4. Open the **Cookie-Editor** extension and **export your cookies** in **JSON format**.
> 5. Copy the exported cookie data and **paste it into the input field `cookies`**.
>    <img src="https://i.ibb.co/qLBF3mBk/cookies-1.png" alt="Example 1" width="300" /> <img src="https://i.ibb.co/5xrzXL9R/cookies-2.png" alt="Example 2" width="300" /> <img src="https://i.ibb.co/Ld5FCNSM/cookies-3.png" alt="Example 3" width="250" />
> 6. Make sure that the cookies have this schema defined:

```json
[
    {
        "domain": "housesigma.com",
        "hostOnly": true,
        "httpOnly": false,
        "name": "storeAsyc_desk",
        "path": "/",
        "sameSite": null,
        "secure": false,
        "session": true,
        "storeId": null,
        "value": "YOUR_VALUE" // IMPORTANT: MAKE SURE THAT THIS FIELD IS INCLUDED
    },
    ...The rest of your cookie objects,
]
```

> if `storeAsync_desk` doesn't exist in your cookie or doesn't have a value, then extraction from the local storage is necessary

> step 1: open browser dev tools from the site

> step 2: click on `Application` > <img src="https://i.ibb.co/ZpXLDQFJ/step-2.png" alt="Example 3" width="450" />

> step 3: open local storage tab and click on `https://housesigma.com/`, you will see the stored values related to your current sessions
> <img src="https://i.ibb.co/xqWJhSF9/step-3.png" alt="Example 3" width="450" />

> step 4: copy the value from the `access_token` key and add it in the `token` field in the actor input schema
> <img src="https://i.ibb.co/MD3DJ60C/step-4.png" alt="Example 3" width="450" />

> 7. Go to [Watched Area Inventory](https://housesigma.com/user/watched/areas-summary)
> 8. Create a new watched area or select an existing one.
> 9. Copy either the polygon ID or the watched area URL, and paste it into the appropriate field in the input schema.

---

## Input 📥

To use this actor, you need to provide the following input:

- Field: **startUrls**
  - Type: array
  - Required: No
  - Description: URLs to start with.
  - Example: `[{"url": "https://www.housesigma.com/property-for-sale/"}]`
- Field: **maxItems**
  - Type: integer
  - Required: Yes
  - Description: Limit the number of items to be scraped (0 for unlimited)
  - Default: 10
- Field: **proxyConfiguration**
  - Type: object
  - Required: No
  - Description: Your proxy configuration from Apify
  - Default: `{"useApifyProxy": true, "apifyProxyGroups": []}`
- Field: **query**
  - Type: string
  - Required: No
  - Description: Search query
- Field: **listType**
  - Type: array
  - Required: No
  - Description: Type of property
  - Options: "1" => "For Sale", "2" => "For Rent"
- Field: **houseType**
  - Type: array
  - Required: No
  - Description: Type of property
  - Options Example: "D." => "Detached", "S." => "Semi-Detached"
- Field: **priceMin**
  - Type: integer
  - Required: No
  - Description: Minimum price
- Field: **priceMax**
  - Type: integer
  - Required: No
  - Description: Maximum price
- Field: **listingDays**
  - Type: array
  - Required: No
  - Description: Number of days
  - Options Example: "-15" => "More than 15 days ago", "-30" => "More than 30 days ago", "-60" => "More than 60 days ago", "-90" => "More than 90 days ago"
- Field: **polygonId**
  - Type: string
  - Required: No
  - Description: Add your watched area polygon id found from here `https://housesigma.com/user/watched/areas-summary`
- Field: **mapZoom**
  - Type: integer
  - Required: No
  - Description: Map zoom value
- Field: **token**
  - Type: string
  - Required: No
  - Description: Add your token here for extracting data that requires auth (watched areas)
- Field: **cookies**
  - Type: array
  - Required: No
  - Description: Add cookies for extracting data that requires auth (watched areas)

Note: You must provide either `query` or `listType`, `houseType`, `priceMin`, `priceMax`, `listingDays`, `polygonId` parameters or `startUrls`. The `maxItems` parameter is required.

## Output 📤

An example output looks like this:

```json
{
  "url": "https://housesigma.com/on/windsor-real-estate/1183-felix-avenue/home/L4KAX7N9J1zyeRPJ/",
  "picture": "https://housesigma.com/bkv2/img/image_coming_soon_100.png",
  "houseType": "House, Detached, Single Family, Freehold",
  "address": "1183 Felix AVENUE, Windsor, ",
  "status": "For Lease",
  "dateAdded": "2025-06-09",
  "community": "Sandwich",
  "municipality": "Windsor",
  "municipalityArea": null,
  "country": "CA",
  "province": "Ontario",
  "crossStreet": "",
  "bedroom": 3,
  "bedroomPlus": 0,
  "washroom": 1,
  "garage": null,
  "price": 2300,
  "brokerage": "JUMP REALTY INC.",
  "tax": "$- / -",
  "propertyType": "House, Detached, Single Family, Freehold, Detached",
  "buildingAge": "-",
  "houseArea": "- feet²",
  "lotSize": "null x null",
  "parking": "-",
  "basement": "",
  "listing": "25014527",
  "dataSource": "realtor.ca",
  "daysOnSite": "0 days"
}
```

## How many job listings can the Housesigma Scraper extract?

The Housesigma Scraper uses pagination to extract all job listings from Housesigma. You can control the number of job listings to scrape by setting the `maxItems` input parameter. If you don't set the `maxItems` parameter, the scraper will extract all job listings available on the website.

## Why use the Jobup.ch Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape job posts in a programmatic way.

- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input the query you want to scrape and the scraper will do the rest.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## Need to scrape other real estate platforms?

Here are some other real estate platform scrapers you might find useful:

- United States 🇺🇸

  - [Redfin Scraper](https://apify.com/lexis-solutions/redfin-scraper) - Extract property listings from Redfin, one of America's leading real estate platforms

- United Kingdom 🇬🇧

  - [OnTheMarket Scraper](https://apify.com/lexis-solutions/onthemarket-com-scraper) - Collect property listings from OnTheMarket.com, a major UK property portal

- France 🇫🇷

  - [SeLoger Scraper](https://apify.com/lexis-solutions/seloger-scraper) - Extract detailed property listings from SeLoger, France's leading real estate platform

- Nordic Countries

  - [Hemnet.se Scraper](https://apify.com/lexis-solutions/hemnet-se-scraper) - Sweden's largest property marketplace
  - [Boligsiden.dk Scraper](https://apify.com/lexis-solutions/boligsiden-dk-scraper) - Denmark's leading real estate portal
  - [Vuokraovi Scraper](https://apify.com/lexis-solutions/vuokraovi-properties-scraper) - Finland's top rental property platform

- Switzerland 🇨🇭

  - [FlatFox.ch Scraper](https://apify.com/lexis-solutions/flatfox-ch-properties-scraper) - Extract property listings from FlatFox.ch, Switzerland's property platform

- Netherlands 🇳🇱
  - [Pararius Scraper](https://apify.com/lexis-solutions/pararius) - Collect property listings from Pararius.com for the Dutch real estate market
  - [Kamernet Scraper](https://apify.com/lexis-solutions/kamernet-scraper) - Extract rental listings from Kamernet.nl, Netherlands' largest rental platform

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://www.housesigma.com
