In this scenario, we start with a single feed consisting of `SessionSeries` specifying an `EventSchedule`. We normalise this to two `ScheduledSession`s.

The reason this is expanded to only two `ScheduledSession`s is that many organisations only publish their data two weeks in advance; we therefore take this as a norm, rather than expanding indefinitely.

## Before normalisation
```
"items": [{
  "state": "updated",
  "kind": "SessionSeries",
  "id": "48ew6f4x34j7",
  "modified": 1567591173,
  "data": {
    "@context": [
      "https://openactive.io/",
      "https://openactive.io/ns-beta"
    ],
    "@type": "SessionSeries",
    "@id": "https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7",
    "name": "Bounce in Bishops Stortford - Child Friendly",
    "description": "Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking > Ticket Options > Change Date. Please note 'Bring a Friend' tickets types cannot be transferred or split once booked. 'Child friendly' means you can bring kids into the studio. 'Blast' classes are 45 minute sessions including hand weights. 'Bambino' classes are specifically for children. 'Balance' classes are yoga based sessions. Some sessions feature strobe lighting.",
    "url": "https://bookwhen.com/bouncebishopsstortford?r=oa",
    "activity": [{
      "@id": "https://openactive.io/activity-list#94ab96ff-c17d-4f20-a2fc-234f0b4bfb54",
      "@type": "Concept",
      "prefLabel": "Bounce",
      "inScheme": "https://openactive.io/activity-list"
    }],
    "offers": [{
        "name": "Early Bird",
        "description": "Book at least 7 days in advance and save.",
        "price": "6.00",
        "priceCurrency": "GBP",
        "@type": "Offer"
      },
      {
        "name": "Bring A Friend",
        "description": "Valid for 2 spaces at the same session.\nNote: non-amendable ticket once booked.",
        "price": "13.00",
        "priceCurrency": "GBP",
        "@type": "Offer",
        "beta:groupTicket": {
          "beta:minPeople": 2,
          "beta:maxPeople": 2
        }
      },
      {
        "name": "Single Session",
        "description": "Valid for 1 space at 1 session.",
        "price": "6.00",
        "priceCurrency": "GBP",
        "@type": "Offer"
      }
    ],
    "genderRestriction": "https://openactive.io/NoRestriction",
    "maximumAttendeeCapacity": 13,
    "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
    "beta:formattedDescription": "<ul>\n<li>Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking &gt; Ticket Options &gt; Change Date.</li>\n<li>Please note 'Bring a Friend' tickets types cannot be transferred or split once booked.</li>\n<li>'Child friendly' means you can bring kids into the studio.</li>\n<li>'Blast' classes are 45 minute sessions including hand weights.</li>\n<li>'Bambino' classes are specifically for children.</li>\n<li>'Balance' classes are yoga based sessions.</li>\n<li>Some sessions feature strobe lighting.</li>\n</ul>\n",
    "organizer": {
      "@type": "Organization",
      "@id": "https://bookwhen.com/api/openactive/organizers/rzt4oz8h0tb6",
      "beta:website": "https://bouncefitbody.com",
      "name": "​(( BOUNCE ))™",
      "email": "bounce@bouncefitbody.com"
    },
    "location": {
      "@id": "https://bookwhen.com/api/openactive/locations/q5wj7x09uvu1",
      "@type": "Place",
      "description": "",
      "address": "Thorley Community Centre\nFriedberg Avenue\nBishop's Stortford\nCM23 4RF",
      "geo": {
        "type": "GeoCoordinates",
        "latitude": 51.8611888,
        "longitude": 0.1421689
      }
    },
    "eventSchedule": [{
      "scheduledEventType": "ScheduledSession",
      "scheduleTimezone": "Europe/London",
      "repeatFrequency": "P1W",
      "startDate": "2017-03-09",
      "duration": "PT1H",
      "byDay": [
        "https://schema.org/Thursday"
      ],
      "startTime": "09:30:00",
      "endTime": "10:30:00",
      "exceptDate": [
        "2017-05-04T08:30:00Z",
        "2017-06-08T08:30:00Z",
        "2017-09-07T08:30:00Z",
        "2017-10-26T08:30:00Z",
        "2018-03-01T09:30:00Z",
        "2018-08-02T08:30:00Z",
        "2019-03-21T09:30:00Z",
        "2019-05-02T08:30:00Z",
        "2019-05-23T08:30:00Z",
        "2019-08-08T08:30:00Z",
        "2019-12-26T09:30:00Z",
        "2019-12-12T09:30:00Z",
        "2020-03-19T09:30:00Z",
        "2020-03-26T09:30:00Z",
        "2020-04-02T08:30:00Z",
        "2020-04-09T08:30:00Z",
        "2020-04-16T08:30:00Z",
        "2020-04-23T08:30:00Z"
      ],
      "@type": "Schedule",
      "beta:urlTemplate": "https://bookwhen.com/bouncebishopsstortford/e/ev-sqxe-{YYYYMMDDHHMISS}?r=oa"
    }]
  }
}]
```

## After normalisation

```
"items": [
  {
    "state": "updated",
    "kind": "ScheduledSession",
    "id": "https://bookwhen.com/bouncebishopsstortford/e/ev-sqxe-20190319093000?r=oa",
    "modified": 1567591173,
      "provenanceInformation" : {
        "feedUrl" : ["https://bookwhen.com/api/openactive/sessionseries"],
        "publisherName": "Bookwhen"
      },
     "data": {
      "@context": [
        "https://openactive.io/",
        "https://openactive.io/ns-beta"
      ],
      "@type": "ScheduledSession",
      "@id": "https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7",
      "name": "Bounce in Bishops Stortford - Child Friendly",
      "description": "Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking > Ticket Options > Change Date. Please note 'Bring a Friend' tickets types cannot be transferred or split once booked. 'Child friendly' means you can bring kids into the studio. 'Blast' classes are 45 minute sessions including hand weights. 'Bambino' classes are specifically for children. 'Balance' classes are yoga based sessions. Some sessions feature strobe lighting.",
        "provenanceInformation" : {
          "feedUrl" : ["https://bookwhen.com/api/openactive/sessionseries"],
          "publisherDescription": "Bookwhen Fitness Event Data",
          "publisherId": "https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7",
          "parentId":["https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7"]
        },
      "url": "https://bookwhen.com/bouncebishopsstortford?r=oa",
      "activity": [
        {
          "@id": "https://openactive.io/activity-list#94ab96ff-c17d-4f20-a2fc-234f0b4bfb54",
          "@type": "Concept",
          "prefLabel": "Bounce",
          "inScheme": "https://openactive.io/activity-list"
        }
      ],
      "offers": [
        {
          "name": "Early Bird",
          "description": "Book at least 7 days in advance and save.",
          "price": 6,
          "priceCurrency": "GBP",
          "@type": "Offer"
        },
        {
          "name": "Bring A Friend",
          "description": "Valid for 2 spaces at the same session.\nNote: non-amendable ticket once booked.",
          "price": 13,
          "priceCurrency": "GBP",
          "@type": "Offer",
          "beta:groupTicket": {
            "beta:minPeople": 2,
            "beta:maxPeople": 2
          }
        },
        {
          "name": "Single Session",
          "description": "Valid for 1 space at 1 session.",
          "price": 6,
          "priceCurrency": "GBP",
          "@type": "Offer"
        }
      ],
      "genderRestriction": "https://openactive.io/NoRestriction",
      "maximumAttendeeCapacity": 13,
      "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
      "beta:formattedDescription": "<ul>\n<li>Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking &gt; Ticket Options &gt; Change Date.</li>\n<li>Please note 'Bring a Friend' tickets types cannot be transferred or split once booked.</li>\n<li>'Child friendly' means you can bring kids into the studio.</li>\n<li>'Blast' classes are 45 minute sessions including hand weights.</li>\n<li>'Bambino' classes are specifically for children.</li>\n<li>'Balance' classes are yoga based sessions.</li>\n<li>Some sessions feature strobe lighting.</li>\n</ul>\n",
      "organizer": {
        "@type": "Organization",
        "@id": "https://bookwhen.com/api/openactive/organizers/rzt4oz8h0tb6",
        "beta:website": "https://bouncefitbody.com",
        "name": "​(( BOUNCE ))™",
        "email": "bounce@bouncefitbody.com"
      },
      "location": {
        "@id": "https://bookwhen.com/api/openactive/locations/q5wj7x09uvu1",
        "@type": "Place",
        "name": "Thorley Community Centre",
        "address": {
          "@type": "PostalAddress",
          "streetAddress": "Friedberg Avenue",
          "postalCode": "CM23 4RF",
          "addressLocality": "Bishop's Stortford"
        },
        "geo": {
          "type": "GeoCoordinates",
          "latitude": 51.8611888,
          "longitude": 0.1421689
        }
      },
      "startDate": "2017-03-09T09:30:00Z",
      "endDate": "2017-03-09T10:30:00Z",
      "duration": "PT1H",
      "beta:scheduleTimezone": "Europe/London",
      "eventStatus": "https://schema.org/EventScheduled"
    }
  },
  {
    {
      "state": "updated",
      "kind": "ScheduledSession",
      "id": "https://bookwhen.com/bouncebishopsstortford/e/ev-sqxe-20190326093000?r=oa",
      "modified": 1567591173,
      "data": {
        "@context": [
          "https://openactive.io/",
          "https://openactive.io/ns-beta"
        ],
        "@type": "ScheduledSession",
        "@id": "https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7",
        "provenanceInformation" : {
          "feedUrl" : ["https://bookwhen.com/api/openactive/sessionseries"],
          "publisherDescription": "Bookwhen Fitness Event Data",
          "publisherId": "https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7",
          "parentId":["https://bookwhen.com/api/openactive/sessionseries/48ew6f4x34j7"]
        },
        "name": "Bounce in Bishops Stortford - Child Friendly",
        "description": "Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking > Ticket Options > Change Date. Please note 'Bring a Friend' tickets types cannot be transferred or split once booked. 'Child friendly' means you can bring kids into the studio. 'Blast' classes are 45 minute sessions including hand weights. 'Bambino' classes are specifically for children. 'Balance' classes are yoga based sessions. Some sessions feature strobe lighting.",
        "url": "https://bookwhen.com/bouncebishopsstortford?r=oa",
        "activity": [
          {
            "@id": "https://openactive.io/activity-list#94ab96ff-c17d-4f20-a2fc-234f0b4bfb54",
            "@type": "Concept",
            "prefLabel": "Bounce",
            "inScheme": "https://openactive.io/activity-list"
          }
        ],
        "offers": [
          {
            "name": "Early Bird",
            "description": "Book at least 7 days in advance and save.",
            "price": 6,
            "priceCurrency": "GBP",
            "@type": "Offer"
          },
          {
            "name": "Bring A Friend",
            "description": "Valid for 2 spaces at the same session.\nNote: non-amendable ticket once booked.",
            "price": 13,
            "priceCurrency": "GBP",
            "@type": "Offer",
            "beta:groupTicket": {
              "beta:minPeople": 2,
              "beta:maxPeople": 2
            }
          },
          {
            "name": "Single Session",
            "description": "Valid for 1 space at 1 session.",
            "price": 6,
            "priceCurrency": "GBP",
            "@type": "Offer"
          }
        ],
        "genderRestriction": "https://openactive.io/NoRestriction",
        "maximumAttendeeCapacity": 13,
        "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
        "beta:formattedDescription": "<ul>\n<li>Bookings can be transferred up to 48hrs prior to class start for another class within 2 weeks (of same value at same location). Go to your email confirmation: View booking &gt; Ticket Options &gt; Change Date.</li>\n<li>Please note 'Bring a Friend' tickets types cannot be transferred or split once booked.</li>\n<li>'Child friendly' means you can bring kids into the studio.</li>\n<li>'Blast' classes are 45 minute sessions including hand weights.</li>\n<li>'Bambino' classes are specifically for children.</li>\n<li>'Balance' classes are yoga based sessions.</li>\n<li>Some sessions feature strobe lighting.</li>\n</ul>\n",
        "organizer": {
          "@type": "Organization",
          "@id": "https://bookwhen.com/api/openactive/organizers/rzt4oz8h0tb6",
          "beta:website": "https://bouncefitbody.com",
          "name": "​(( BOUNCE ))™",
          "email": "bounce@bouncefitbody.com"
        },
        "location": {
          "@id": "https://bookwhen.com/api/openactive/locations/q5wj7x09uvu1",
          "@type": "Place",
          "name": "Thorley Community Centre",
          "address": {
            "@type": "PostalAddress",
            "streetAddress": "Friedberg Avenue",
            "postalCode": "CM23 4RF",
            "addressLocality": "Bishop's Stortford"
          },
          "geo": {
            "type": "GeoCoordinates",
            "latitude": 51.8611888,
            "longitude": 0.1421689
          }
        },
        "startDate": "2017-03-16T09:30:00Z",
        "endDate": "2017-04-16T10:30:00Z",
        "duration": "PT1H",
        "beta:scheduleTimezone": "Europe/London",
        "eventStatus": "https://schema.org/EventScheduled"
      }
    }]
```