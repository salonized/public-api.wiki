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
  "services": [{
    "id": 4751,
    "name": "Facial",
    "sort_order": 0,
    "duration": 30,
    "buffer": 90,
    "price": 5000,
    "category_id": 36654,
    "category_name": "Algemeen"
  }]
}
```

Nu kun je met een id (of meerdere ids) van diensten een lijst met beschikbaarheid opvragen via de volgende endpoint:
https://sjaak-ridder.salonized.com/bookings/timeslots?service_ids=107892,107883&date=2017-05-01

Ook kun je een lijst opvragen met datums waar er beschikbaarheid is:
https://sjaak-ridder.salonized.com/bookings/available_days?service_ids=107892,107883&date=2017-04-01
Deze endpoint geeft een maximum periode van 6 weken terug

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
