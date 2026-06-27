[Homegate Property Search Scraper](https://apify.com/ecomscrape/homegate-property-search-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Homegate.ch Property Search Scraper - Advanced Real Estate Data Extraction Tool

## Introduction

Homegate.ch stands as Switzerland's largest real estate marketplace, featuring over 100,000 current properties and receiving more than 200 million page views monthly. For real estate professionals, investors, market researchers, and property developers, accessing this vast database of Swiss property information is crucial for making informed decisions. However, manually browsing through thousands of listings to gather market intelligence, compare prices, or analyze trends is time-consuming and inefficient.

The Homegate.ch Property Search Scraper addresses this challenge by providing automated data extraction capabilities, enabling users to collect comprehensive property information at scale. Whether you're conducting market research, tracking property trends, or building competitive analysis reports, this scraper transforms hours of manual work into minutes of automated data collection.

## Overview of the Homegate.ch Scraper

The Homegate.ch Property Search Scraper is a sophisticated data extraction tool designed specifically for Switzerland's premier real estate platform. This scraper efficiently navigates through property search result pages, extracting detailed listing information while respecting the platform's structure and maintaining data integrity.

**Key Features:**

- **Automated Property Data Collection**: Extracts comprehensive property details from search result pages
- **Proxy Support**: Includes residential proxy integration to ensure reliable access without detection
- **Scalable Processing**: Handles multiple URLs simultaneously with configurable item limits
- **Retry Mechanism**: Built-in error handling with configurable retry attempts for robust data collection
- **Swiss Market Focus**: Optimized specifically for Swiss property market data and regional requirements

**Target Users:**

- Real estate professionals and agents
- Property investors and analysts
- Market researchers and consultants
- Property management companies
- Academic researchers studying housing markets

## Input and Output Details

Example url 1: [https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list](https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list)

Example url 2: [https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list?loc=geo-city-dachsen](https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list?loc=geo-city-dachsen)

Example url 3: [https://www.homegate.ch/rent/real-estate/city-huemoz/matching-list?loc=geo-city-tubach](https://www.homegate.ch/rent/real-estate/city-huemoz/matching-list?loc=geo-city-tubach)

Example Screenshot of property list by query page:

![](https://images.apifyusercontent.com/003Qq59bju2NjkaBqBPf4fTlpFUEhf0fs5Eh-6yFN0k/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby83dEdaUU5iMy9TY3JlZW5zaG90LWZyb20tMjAyNS0wOC0xMy0xNy00My0yMC5wbmc.webp)

### Input Format

The scraper accepts a JSON configuration that defines the scraping parameters and target URLs. Here's the detailed input structure:

#### Scrape with Urls:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "max_items_per_url": 20,
  "urls": [ // Links to property list by query pages.
    "https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list",
    "https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list?loc=geo-city-dachsen",
    "https://www.homegate.ch/rent/real-estate/city-huemoz/matching-list?loc=geo-city-tubach"
  ]
}
```

*When you provide a list of URLs from search result pages for scraping, all options in the "scrape with search filters" section will be disabled. The system will only collect data from the URLs you specified, and the "scrape with urls" method will use the options listed below:*

- **ignore_url_failures**: Continue scraping even if some URLs fail (true/false)
- **urls**: Target.com category or search result URLs to scrape (set to null when using keyword search)

#### Scrape with Filters options:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "max_items_per_url": 20,
  "country": ["india"],
  "zipcode": ["5000", "5004"],
  "city": ["huemoz", "englisberg"],
  "search_in": "buy",
  "search_range": "50000",
  "category": "apartment",
  "page": 2,
  "sort_by": "resultingSearchablePrice-asc",
  "price_from": 150000,
  "price_to": 800000,
  "room_from": 1,
  "room_to": 3.5,
  "living_space_from": 0,
  "living_space_to": 0,
}
```

*When using search filters for scraping, you need to leave the urls field in the configuration empty (or set it to null) of "scrape with urls". The "scrape with search filters" method will use the options listed below:*

- **country**: Array of countries. Filter properties by country (e.g., `"india"`, `"switzerland"`).
- **zipcode**: Array of zip codes. Filter properties by their specific zip code(s).
- **city**: Array of city names. Filter properties to only those in specific cities.
- **search_in**: Main listing type, such as `"buy"` (purchase) or `"rent"` (rental). *This field is required in this use case.*
- **search_range**: Search radius from the specified location, in kilometers.
- **category**: Property type you want to search, e.g., `"apartment"`, `"house"`, etc. *This field is required in this use case.*
- **page**: The result page to start from.
- **sort_by**: Sort order for results (e.g., by resultingSearchablePrice-asc, dateCreated-desc, etc.).
- **price_from**: Minimum price.
- **price_to**: Maximum price.
- **room_from**: Minimum number of rooms.
- **room_to**: Maximum number of rooms.
- **living_space_from**: Minimum living space (m²).
- **living_space_to**: Maximum living space (m²).

#### General options:

*Here are the general options that apply to all scraping modes:*

- **max_retries_per_url**: Parameter sets the maximum number of retry attempts for each URL, ensuring robust data collection even when facing temporary network issues or server responses. Setting this to 2 provides a good balance between thoroughness and efficiency.
- **proxy settings**: Essential for avoiding detection and regional data access

- **useApifyProxy**: Enables Apify's proxy service (true/false)
- **apifyProxyGroups**: Type of proxy to use (e.g., "RESIDENTIAL" for residential IPs)
- **apifyProxyCountry**: Country code for proxy location (e.g., "SG" for Singapore)
- **max_items_per_url**: Parameter controls how many business listings are extracted from each search results page. Setting this to 20 provides a manageable batch size while allowing for comprehensive data collection across multiple pages.

### Output Format

You get the output from the Homegate.ch Property Search Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of property information
  {
  "listing_type": {
    "type": "STANDARD"
  },
  "listing": {
    "address": {
      "geo_coordinates": {
        "accuracy": "MEDIUM",
        "latitude": 47.3989497,
        "longitude": 8.6118828
      },
      "locality": "Dübendorf",
      "postal_code": "8600",
      "street": "Birchlenstr. 37"
    },
    "categories": [
      "APARTMENT",
      "DUPLEX"
    ],
    "characteristics": {
      "has_nice_view": true,
      "distance_kindergarten": 500,
      "has_balcony": true,
      "distance_primary_school": 200,
      "distance_public_transport": 400,
      "living_space": 80,
      "number_of_rooms": 3.5,
      "floor": 2,
      "distance_shop": 400,
      "year_built": 1992,
      "year_last_renovated": 1992
    },
    "id": "4002154320",
    "localization": {
      "de": {
        "urls": [],
        "text": {
          "title": "Eine schöne 3.5-Zimmerwohnung im Herzen von Dübendorf",
          "description": "Nach Vereinbarung vermieten wir dieses exklusive Mietobjekt für Kurzentschlossene.Der Ausbaustandard der Maisonettewohnung zeigt sich wie folgt:Küche mit Geschirrspüler/GlaskeramikWohn-/Esszimmer mit ParkettbodenSchlafzimmer mit LaminatbodenBad mit Plattenboden Wohnzimmer mit gemütlichem CheminéeZwei grossartige Terrassen, welche den ganzen Tag zum Sonne tanken einladen, runden das Bild dieser charmanten Wohnung ab. Ein Kellerabteil gehört ebenfalls zur Wohnung dazu. Die allgemeine Waschküche befindet sich im Untergeschoss.Einkaufsmöglichkeiten, öffentlicher Verkehr, Kindergarten, Primar- und Sekundarschule sind in wenigen Gehminuten erreichbar.Ein Einstellplatz für CHF 135.00/Monat kann ebenfalls dazu gemietet werden.Haben wir Ihr Interesse geweckt? Dann freuen wir uns über Ihre Kontaktaufnahme!"
        },
        "attachments": [
          {
            "file": "1277.02.0202-20241001-1359.5c5950022c04bb1ce0c56db55806037eba0500b2.png",
            "type": "IMAGE",
            "title": "Aussenansicht.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/379f7316cbb988f61fc50ca55298f437.png"
          },
          {
            "file": "1277.02.0202-20250410-1638.23d687dac6110115bed616d73b2cb05e49542e54.png",
            "type": "IMAGE",
            "title": "Wohnzimmer.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/a0d792ca15c3975d497138add702353a.png"
          },
          {
            "file": "1277.02.0202-20250410-1638.0de5dc02c04ee410d1a82394fedd1cf02176ea45.png",
            "type": "IMAGE",
            "title": "Kueche_2.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/ec0500d18b576113f04e30c4cce39834.png"
          },
          {
            "file": "1277.02.0202-20250410-1637.39351320d1bcbcf8038980a5fa27c3d6642308d6.png",
            "type": "IMAGE",
            "title": "Zimmer.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/fc6b1d165d790cfa586c98e4b2ae7ff1.png"
          },
          {
            "file": "1277.02.0202-20250410-1637.a1387696e7829b2bac3c0b28b862b3cc30034b3f.png",
            "type": "IMAGE",
            "title": "Zimmer_2.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/ed9a29050b205e08a9827390f65d18f6.png"
          },
          {
            "file": "1277.02.0202-20250410-1640.393b666f5ead6b6717cdc19bef59bb20430e2ae1.png",
            "type": "IMAGE",
            "title": "Treppe.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/52a1a642745dca2a26268ef3d330c522.png"
          },
          {
            "file": "1277.02.0202-20250410-1638.bf137ed76fc6bc124471696f5dbb357b7ffcc429.png",
            "type": "IMAGE",
            "title": "Untergeschoss.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/5f78ddf7e620150559cd916a633f120e.png"
          },
          {
            "file": "1277.02.0202-20250410-1638.7c3aecafa55dec82a0782ddbddf75a93f18d389d.png",
            "type": "IMAGE",
            "title": "Korridor.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/d8210148516111105211af24facddb47.png"
          },
          {
            "file": "1277.02.0202-20250410-1637.a0782f41b8d52a2e48c5981df704a9dcc734f724.png",
            "type": "IMAGE",
            "title": "Sep._WC.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/b99da097f0da412115c92ee8d1a38043.png"
          },
          {
            "file": "1277.02.0202-20250410-1638.5d180e43fff4c83a3b0ea3118eaa4749ff1a7a30.png",
            "type": "IMAGE",
            "title": "Badezimmer.jpg",
            "url": "https://media2.homegate.ch/listings/v2/deg/4002154320/image/bf92784f52253ed1a490c378b23cd2d2.png"
          }
        ]
      },
      "en": {
        "is_machine_translated": true,
        "text": {
          "title": "A beautiful 3.5-room apartment in the heart of Dübendorf",
          "description": "By appointment, we rent out this exclusive rental property for the spontaneous.The standard of the maisonette apartment is as follows:Kitchen with dishwasher/glass ceramicLiving/dining room with parquet floorBedroom with laminate floorBathroom with plate floorLiving room with cozy chimneyTwo great terraces, which invite you to soak up the sun all day, round off the picture of this charming apartment.A cellar compartment also belongs to the apartment. The general laundry room is located in the basement.Shopping opportunities, public transport, kindergarten, primary and secondary school are within a few minutes' walk.A parking space for CHF 135.00/month can also be rented.Have we sparked your interest? Then we look forward to your contact!"
        },
        "attachments": []
      },
      "it": {
        "is_machine_translated": true,
        "text": {
          "title": "Un bell'appartamento di 3.5 locali nel cuore di Dübendorf",
          "description": "Su appuntamento, affittiamo questa proprietà esclusiva per gli spontanei.Lo standard dell'appartamento a mansarda è il seguente:Cucina con lavastoviglie/vetroceramicaSoggiorno/pranzo con pavimento in parquetCamera da letto con pavimento in laminatoBagno con pavimento in piastrelleSoggiorno con camino accoglienteDue grandi terrazze, che invitano a godersi il sole tutto il giorno, completano l'immagine di questo appartamento affascinante.Un compartimento della cantina appartiene anche all'appartamento. La lavanderia generale si trova nel seminterrato.Le opportunità di shopping, i trasporti pubblici, l'asilo nido, la scuola primaria e secondaria sono raggiungibili in pochi minuti a piedi.Un posto auto per CHF 135,00 al mese può anche essere affittato.Abbiamo suscitato il tuo interesse? Allora ci rallegriamo del tuo contatto!"
        },
        "attachments": []
      },
      "fr": {
        "is_machine_translated": true,
        "text": {
          "title": "Un bel appartement 3.5 pièces au cœur de Dübendorf",
          "description": "Sur rendez-vous, nous louons cet objet de location exclusif pour les décideurs rapides.Le standard de l'appartement en duplex est le suivant :Cuisine avec lave-vaisselle/verre céramiqueSalle à manger/salon avec parquetChambre à coucher avec sol stratifiéSalle de bain avec sol en plaquesSalon avec cheminée confortableDeux grandes terrasses, qui invitent à se prélasser au soleil toute la journée, complètent l'image de cet appartement charmant.Un compartiment de cave appartient également à l'appartement. La buanderie générale se trouve au sous-sol.Les possibilités de shopping, les transports en commun, la garderie, l'école primaire et secondaire sont accessibles en quelques minutes à pied.Un emplacement de parking pour CHF 135,00 par mois peut également être loué.Nous avons suscité votre intérêt ? Alors nous nous réjouissons de votre prise de contact !"
        },
        "attachments": []
      },
      "de_de": {
        "is_machine_translated": false,
        "text": {
          "title": "Eine schöne 3.5-Zimmerwohnung im Herzen von Dübendorf",
          "description": "Nach Vereinbarung vermieten wir dieses exklusive Mietobjekt für Kurzentschlossene.<br /><br />Der Ausbaustandard der Maisonettewohnung zeigt sich wie folgt:<br /><br />Küche mit Geschirrspüler/Glaskeramik<br />Wohn-/Esszimmer mit Parkettboden<br />Schlafzimmer mit Laminatboden<br />Bad mit Plattenboden <br />Wohnzimmer mit gemütlichem Cheminée<br /><br />Zwei grossartige Terrassen, welche den ganzen Tag zum Sonne tanken einladen, runden das Bild dieser charmanten Wohnung ab. <br /><br />Ein Kellerabteil gehört ebenfalls zur Wohnung dazu. Die allgemeine Waschküche befindet sich im Untergeschoss.<br /><br />Einkaufsmöglichkeiten, öffentlicher Verkehr, Kindergarten, Primar- und Sekundarschule sind in wenigen Gehminuten erreichbar.<br /><br />Ein Einstellplatz für CHF 135.00/Monat kann ebenfalls dazu gemietet werden.<br /><br />Haben wir Ihr Interesse geweckt? Dann freuen wir uns über Ihre Kontaktaufnahme!<br />"
        }
      },
      "primary": "de"
    },
    "meta": {
      "created_at": "2025-05-01T00:02:37.266Z"
    },
    "offer_type": "RENT",
    "platforms": [
      "homegate",
      "immoscout24",
      "alleimmobilien",
      "home",
      "immostreet",
      "anibis",
      "tutti"
    ],
    "prices": {
      "rent": {
        "area": "ALL",
        "interval": "MONTH",
        "net": 2280,
        "gross": 2610,
        "extra": 330
      },
      "currency": "CHF"
    }
  },
  "listing_card": {
    "size": "L"
  },
  "id": "4002154320",
  "url": "https://www.homegate.ch/rent/4002154320",
  "listing_scores": {
    "listing_completeness_score": 5,
    "package_score": 4
  },
  "lister_branding": {
    "logo_url": "https://media2.homegate.ch/t_customer_logo/logos/l_deg_v1.gif",
    "is_quality_partner": false,
    "subscription_type": "Professional",
    "is_premium_branding": false
  },
  "remote_viewing": false,
  "from_url": "https://www.homegate.ch/rent/real-estate/city-duebendorf/matching-list?ep=2"
}, // ... Many other property details
]
```

The scraper returns structured property data with the following fields:

**Core Output Fields:**

- **Listing Type**: Categorizes the property (rental, sale, commercial) - crucial for market segmentation analysis
- **Listing**: Contains the main property information including title, description, and basic details
- **Listing Card**: Provides the summary view data as displayed in search results - useful for quick property overviews
- **ID**: Unique identifier for each property listing - essential for tracking and avoiding duplicates in datasets
- **URL**: Direct link to the individual property page - enables detailed follow-up analysis or verification
- **Listing Scores**: Platform-generated quality or popularity metrics - valuable for understanding property competitiveness
- **Lister Branding**: Information about the real estate agency or individual listing the property - useful for market share analysis
- **Remote Viewing**: Indicates availability of virtual tours or remote viewing options - increasingly important in digital property marketing

Each field serves specific analytical purposes, from basic property inventory to advanced market intelligence gathering.

## Usage Instructions

**Option 1: Scrape by Predefined URLs**

1. **Prepare Your URLs**

Identify the specific Homegate.ch search pages you want to scrape. These should be property list pages with your desired filters (location, price range, property type) already applied.
2. **Configure Input Parameters**

Set appropriate retry limits (recommended: 2-3), enable proxy usage for reliable access, and define the maximum items per URL based on your data needs and processing capacity.
3. **Execute the Scraper**

Run the scraper with your configuration. The tool will systematically process each URL, extracting property data while handling potential access issues through the retry mechanism.

---

**Option 2: Scrape by Filters (no URLs required)**

1. **Configure Search Filters**

Leave the `urls` field empty or set it to `null`. Instead, define your filter options such as `country`, `zipcode`, `city`, `search_in`, `category`, `price_from`, `price_to`, etc., to target properties matching your criteria.
2. **Adjust Other Parameters**

Set your `max_retries_per_url`, proxy settings, and maximum number of items (similar to above).
3. **Execute the Scraper**

Run the scraper. The tool will automatically build the search request using your selected filters and collect relevant property data.

---

**Note:**

- When URLs are provided, the filter options will be ignored.
- When using filters, ensure the `urls` field is left empty or set to `null`.

**Best Practices:**

- Use residential proxies to avoid detection and ensure consistent access
- Implement reasonable delays between requests to respect server resources
- Monitor extraction logs for any blocked requests or data quality issues
- Regularly update URLs as search parameters may change over time

**Common Issues and Solutions:**

- **Blocked Access**: Ensure proxy configuration is properly set with Swiss-compatible IP addresses
- **Incomplete Data**: Verify that URLs contain active listings and aren't pointing to empty search results
- **Timeout Errors**: Increase retry limits for areas with slower server response times

## Benefits and Applications

**Time Efficiency**: Automates data collection that would typically require hours of manual browsing, enabling rapid market analysis and reporting.

**Market Intelligence**: Provides comprehensive datasets for analyzing Swiss property trends, pricing patterns, and market dynamics across different regions and property types.

**Competitive Analysis**: Enables real estate professionals to monitor competitor listings, pricing strategies, and market positioning in real-time.

**Investment Decision Support**: Supplies investors with detailed property information and market data necessary for informed investment decisions in the Swiss real estate market.

**Research Applications**: Supports academic and commercial research into Swiss housing markets, urban development patterns, and real estate economics.

## Conclusion

The Homegate.ch Property Search Scraper transforms the complex task of Swiss real estate data collection into an efficient, automated process. By providing comprehensive property information extraction capabilities, this tool empowers users to make data-driven decisions in Switzerland's dynamic property market.

Ready to streamline your Swiss property data collection? Start using the Homegate.ch scraper today and unlock valuable market insights with automated efficiency.

# Related Actors

- [**Homegate Property Details Scraper**](https://apify.com/ecomscrape/homegate-property-details-scraper): Your comprehensive tool for extracting valuable property information from Homegate extensive directory platform.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Homegate.ch Property Search Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.