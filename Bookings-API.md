## General

This page describes several internal API's used to check availability and create online bookings for companies.
It might be possible that a 3rd party encounters issue for example with CORS. Please get in touch with us to get whitelisted.

## Context

Every company has their own unique subdomain. Any API call listed here is called within the micro site of the customer. For example you can check out our demo micro site on https://salonized.salonized.com

## Services list

Simple feed that lists all bookable services including their price and duration.

**URL:** `https://salonized.salonized.com/services.json`  
**RESPONSE:**

```json
{
  "services": [
    {
      "id": 4751,
      "name": "Facial",
      "sort_order": 0,
      "duration": 30,
      "buffer": 90,
      "price": 5000,
      "category_id": 36654,
      "category_name": "Algemeen"
    }
  ]
}
```

## Available days

With a specified service and a given start date you can get a list with all dates that have at least one opening.
This endpoint will return results for a maximum of 6 weeks from the given start date.

**ENDPOINT:** https://salonized.salonized.com/bookings/available_days?service_ids=24956,4750&date=2017-12-01
**RESPONSE:**
```json
{
  "days": [
    "2017-12-01",
    "2017-12-02",
    "2017-12-03",
    "2017-12-04",
    "2017-12-05",
    "2017-12-06",
    "2017-12-07",
    "2017-12-08"
  ]
}
```

## Available times

When you have one or more service ids and a date you can query all available times for this combination of service ids. When supplying multiple id's we see this as one appointment with multiple services scheduled after each other.

**ENDPOINT:** `https://salonized.salonized.com/bookings/timeslots?service_ids=24956,4750&date=2018-06-07`   
**RESPONSE:**
```json
[
  {
  	"full_date": "2018-06-07 09:00",
  	"date": "2018-06-07",
  	"time": "09:00",
  	"display_time": "09:00",
  	"resource_id": 767,
  	"day_part": "morning"
  }, {
  	"full_date": "2018-06-07 09:15",
  	"date": "2018-06-07",
  	"time": "09:15",
  	"display_time": "09:15",
  	"resource_id": 767,
  	"day_part": "morning"
  }
]
```

### Create booking

Uiteindelijk kun je de booking maken door een POST request te sturen naar
https://sjaak-ridder.salonized.com/bookings

De volgende data wordt verwacht:

layout: standalone
booking[resource_id]: 356 *
booking[service_ids][]: 4750
booking[appointment_at]: 2017-06-24 09:00
booking[first_name]: Danny
booking[last_name]: Hiemstra
booking[address]: Herengracht 504
booking[postalcode]: 1017CB
booking[city]: Amsterdam
booking[phone]: 0622073416
booking[email]: dannyhiemstra@gmail.com
booking[notes]: Notes

* resource_id kun je uit de timeslots endpoint halen

Ik vermoed dat je wel wat problemen krijgt met CORS. Laat even weten als je hier tegen aan loopt.
