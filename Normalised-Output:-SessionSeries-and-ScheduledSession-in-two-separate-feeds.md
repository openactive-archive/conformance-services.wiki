In this case we have `SessionSeries` published in one feed and `ScheduledSession`s in another; the two are linked by means of an identifier in the `ScheduledSession.superEvent` field. 

This kind of arrangement is very common: see e.g. https://playwaze.com/OpenData/OpenActive.

Note that the transformation here consists of:

1. Moving the `offers` and `isAvailableForFree` attributes to the resulting `ScheduledSession`
2. Adding provenance information so that clients can, if required, track back the original object in the originating feed

## Before Normalisation

### SessionSeries

```
{
  "state": "updated",
  "kind": "SessionSeries",
  "id": "jifgh8dinma",
  "modified": 1574378246837,
  "data": {
    "@context": "https://openactive.io/",
    "@type": "SessionSeries",
    "@id": "https://playwaze.com/SessionSeries/jifgh8dinma",
    "eventSchedule": [{
      "@type": "Schedule",
      "byDay": [
        "https://schema.org/Thursday"
      ],
      "duration": "PT4H",
      "endTime": "23:00",
      "repeatFrequency": "P7D",
      "scheduledEventType": "ScheduledSession",
      "scheduleTimezone": "Europe/London",
      "startDate": "2019-11-21",
      "endDate": "2020-10-17",
      "startTime": "19:00"
    }],
    "identifier": "jifgh8dinma",
    "name": "No Strings Badminton and coaching Sessions - Thursday evenings 19:00 - 23:00",
    "description": "Pay and play badminton sessions.  Coordinated by a  Badminton England accredited  Level 2 Coach.  Please pay at Reception and hand your receipt to the session organiser.   BE Members £6-00  Non- members £7-00  Minimum age 16yrs.  ",
    "activity": [{
      "@type": "Concept",
      "prefLabel": "General"
    }],
    "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
    "isAccessibleForFree": true,
    "location": {
      "@type": "Place",
      "name": "52.0406224, -0.7594171",
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": 52.0406224,
        "longitude": -0.7594171
      }
    },
    "offers": [{
      "@type": "Offer",
      "@id": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/groupplaymanager-display/w1uebcxqyx2c4&free=true",
      "name": "Free option available",
      "price": 0,
      "priceCurrency": "GBP",
      "url": "https://badmintonengland.playwaze.com/Booking/FindBooking?seriesId=jifgh8dinma&Source=OA"
    }],
    "organizer": {
      "@type": "Organization",
      "@id": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzscommunity-details",
      "name": "National Badminton Centre, Milton Keynes",
      "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/community-about"
    },
    "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/groupplaymanager-display/w1uebcxqyx2c4"
  }
}
```

### ScheduledSession

```
{
  "state": "updated",
  "kind": "ScheduledSession",
  "id": "bzncxfzk8oe",
  "modified": 1574378246837,
  "data": {
    "@context": [
      "https://openactive.io/",
      "https://openactive.io/ns-beta"
    ],
    "@type": "ScheduledSession",
    "@id": "https://playwaze.com/SessionSeries/jifgh8dinma/ScheduledSession/bzncxfzk8oe",
    "identifier": "bzncxfzk8oe",
    "superEvent": "https://playwaze.com/SessionSeries/jifgh8dinma",
    "name": "No Strings Badminton and coaching Sessions - Thursday evenings 19:00 - 23:00",
    "description": "Sessions include a coaching session on basic skills for beginners and intermediate players.    Please pay at reception and hand in your reciept to the session organiser.",
    "activity": [{
      "@type": "Concept",
      "@id": "https://openactive.io/activity-list#c0360db0-a817-4bae-9167-40f89b49fc9e",
      "inScheme": "https://openactive.io/activity-list",
      "prefLabel": "Badminton"
    }],
    "duration": "PT4H",
    "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
    "eventStatus": "https://schema.org/EventScheduled",
    "genderRestriction": "https://openactive.io/NoRestriction",
    "image": [{
      "@type": "ImageObject",
      "url": "https://Playwaze.com/Images/SportsAvatars/badminton.png"
    }],
    "location": {
      "@type": "Place",
      "name": "52.0383757, -0.7858541",
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": 52.0383757,
        "longitude": -0.7858541
      }
    },
    "organizer": {
      "@type": "Organization ",
      "@id": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzscommunity-details",
      "name": "National Badminton Centre, Milton Keynes",
      "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/community-about"
    },
    "startDate": "2019-11-28T19:00:00+00:00",
    "endDate": "2019-11-28T23:00:00+00:00",
    "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/groupplaymanager-display/w1uebcxqyx2c4/20191128",
    "beta:attendeeCount": 1
  }
}
```

## After Normalisation

```
{
  "state": "updated",
  "kind": "ScheduledSession",
  "id": "bzncxfzk8oe",
  "modified": 1574378246837,
  "data": {
    "@context": [
      "https://openactive.io/",
      "https://openactive.io/ns-beta"
    ],
    "@type": "ScheduledSession",
    "@id": "https://playwaze.com/SessionSeries/jifgh8dinma/ScheduledSession/bzncxfzk8oe",
    "identifier": "bzncxfzk8oe",
    "provenanceInformation" : {
        "feedUrl" : [
            "https://playwaze.com/OpenData/ScheduledSessions", 
            "https://playwaze.com/OpenData/SessionSeries"
        ],
        "publisherName": "Playwaze",
        "parentId": [
            "https://playwaze.com/SessionSeries/jifgh8dinma",
            "https://playwaze.com/SessionSeries/jifgh8dinma/ScheduledSession/bzncxfzk8oe"
        ]
     },
    "superEvent": "https://playwaze.com/SessionSeries/jifgh8dinma",
    "name": "No Strings Badminton and coaching Sessions - Thursday evenings 19:00 - 23:00",
    "description": "Sessions include a coaching session on basic skills for beginners and intermediate players.    Please pay at reception and hand in your reciept to the session organiser.",
    "activity": [{
      "@type": "Concept",
      "@id": "https://openactive.io/activity-list#c0360db0-a817-4bae-9167-40f89b49fc9e",
      "inScheme": "https://openactive.io/activity-list",
      "prefLabel": "Badminton"
    }],
    "duration": "PT4H",
    "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
    "eventStatus": "https://schema.org/EventScheduled",
    "genderRestriction": "https://openactive.io/NoRestriction",
    "image": [{
      "@type": "ImageObject",
      "url": "https://Playwaze.com/Images/SportsAvatars/badminton.png"
    }],
    "location": {
      "@type": "Place",
      "name": "52.0383757, -0.7858541",
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": 52.0383757,
        "longitude": -0.7858541
      }
    },
    "organizer": {
      "@type": "Organization",
      "@id": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzscommunity-details",
      "name": "National Badminton Centre, Milton Keynes",
      "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/community-about"
    },
    "startDate": "2019-11-28T19:00:00+00:00",
    "endDate": "2019-11-28T23:00:00+00:00",
    "url": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/groupplaymanager-display/w1uebcxqyx2c4/20191128",
    "beta:attendeeCount": 1,
    "offers": [{
      "@type": "Offer",
      "@id": "https://badmintonengland.playwaze.com/national-badminton-centre-milton-keynes/xdpcp4jkpqzs/groupplaymanager-display/w1uebcxqyx2c4&free=true",
      "name": "Free option available",
      "price": 0,
      "priceCurrency": "GBP",
      "url": "https://badmintonengland.playwaze.com/Booking/FindBooking?seriesId=jifgh8dinma&Source=OA"
    }],
    "isAccessibleForFree": true
  }
}
```