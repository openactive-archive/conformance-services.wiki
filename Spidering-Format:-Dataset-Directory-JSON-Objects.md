As the name indicates, Dataset Directory JSON objects point to datasets.

* they cannot point upwards to Top-Level Directory JSON objects
* they cannot point laterally to other Dataset Directory JSON objects
* they cannot point downwards directly to leaf nodes

```
{
    "@context": "https://schema.org",
    "@type": "DataCatalog",
    "id": "https://opendata.leisurecloud.live/api/datacatalog",
    "dataset": [
        "https://api.activenewham.org.uk/OpenActive/",
        "https://booking.1life.co.uk/OpenActive/",
        "https://data.everyoneactive.com/OpenActive/",
        "https://hsvonline.herts.ac.uk/OpenActive/",
        "https://mws.ledleisure.co.uk/OpenActive/",
        "https://onlinebooking.1610.org.uk/OpenActive/",
        "https://opendata.fusion-lifestyle.com/OpenActive/",
        "https://opendata.fusion-lifestyle.com/OpenActiveTNG/",
        "https://sales360.gladstonesoftware.co.uk/OpenActive/",
        "https://tst.myeveryoneactive.com/OpenActive/",
        "https://uatbook.myeveryoneactive.com/OpenActive/",
        "https://webbookings.blackpool.gov.uk/OpenActive/",
        "https://ymcaspg.leisurecloud.net/OpenActive/"
    ],
    "datePublished": "2020-06-12T10:46:52.2511047+00:00",
    "publisher": {
        "type": "Organization",
        "name": "Gladstone MRM Ltd",
        "url": "https://www.gladstonesoftware.co.uk"
    },
    "license": "https://creativecommons.org/licenses/by/4.0/"
}
```
