# Deliveroo, Uber Eats and Just Eat Menu Prices in London

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Deliveroo, Uber Eats and Just Eat menu prices in London

[Get the full dataset for free](https://www.jsonify.com/datasets/london-delivery-app-venues-and-menus-d603c7022886?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 38
- Last published: 2026-11-08T17:42:33.650984Z

## The brief

> I need this data: Deliveroo, Uber Eats and Just Eat menu prices in London

Summary from the public dataset description.

## London delivery app venues and menus / menu\_items

6,863,924 total rows · 50 sampled · Output revision 5
Published: 2026-11-08T17:42:33.650984Z · Producing pipeline version: 38

[CSV sample](outputs/7f457be47ed7/menu-items-3a06a1b2c7ba/sample.csv) · [JSON sample](outputs/7f457be47ed7/menu-items-3a06a1b2c7ba/sample.json) · [Schema](outputs/7f457be47ed7/menu-items-3a06a1b2c7ba/schema.json)

| media | item\_name | venue\_name | description | categories | category\_context | base\_price | currency |
| --- | --- | --- | --- | --- | --- | --- | --- |
| \{"status": "not\_provided", "image\_url": null} | 🧇 | Wafflemeister \(Marble Arch\) | Classic waffle topped with fresh cream\. | \[\] | \{"basis": "source\_menu\_section", "source\_labels": \["Please Note: In case of deliveries that take long, our fresh cream might melt over the waffle\. If you prefer to have the cream packed separately, please let us know in the order notes\."\], "mapping\_status": "unmapped", "unmapped\_labels": \["Please Note: In case of deliveries that take long, our fresh cream might melt over the waffle\. If you prefer to have the cream packed separately, please let us know in the order notes\."\], "taxonomy\_version": "1\.0"} | 0 | GBP |
| \{"status": "not\_provided", "image\_url": null} | 🧇 | Wafflemeister \(Wimbledon\) | Waffle with freshly whipped cream\. | \[\] | \{"basis": "source\_menu\_section", "source\_labels": \["Sometimes drivers can take a little longer to deliver your freshly made waffle, this might lead to our wonderful fresh cream on the waffle not arriving as it should\.  If you prefer, just let us know in the order notes that you want your cream packed separately\.  Then you can have the perfect Signature waffle every time\.  Enjoy\."\], "mapping\_status": "unmapped", "unmapped\_labels": \["Sometimes drivers can take a little longer to deliver your freshly made waffle, this might lead to our wonderful fresh cream on the waffle not arriving as it should\.  If you prefer, just let us know in the order notes that you want your cream packed separately\.  Then you can have the perfect Signature waffle every time\.  Enjoy\."\], "taxonomy\_version": "1\.0"} | 0 | GBP |
| \{"status": "not\_provided", "image\_url": null} | 내장탕 | Sorabol Restaurant \- Raynes Park | None | \[\{"name": "Soup", "dimension": "food\_type", "category\_id": "food\_type\.soup"}\] | \{"basis": "source\_menu\_section", "source\_labels": \["Korean Soup"\], "mapping\_status": "mapped", "unmapped\_labels": \[\], "taxonomy\_version": "1\.0"} | 11\.9 | GBP |
| \{"status": "not\_provided", "image\_url": null} | 곱창볶음 | Sorabol Restaurant \- Raynes Park | None | \[\] | \{"basis": "source\_menu\_section", "source\_labels": \["Dish"\], "mapping\_status": "unmapped", "unmapped\_labels": \["Dish"\], "taxonomy\_version": "1\.0"} | 14\.9 | GBP |
| \{"status": "observed", "image\_url": "[https://just\-eat\-prod\-eu\-res\.cloudinary\.com/image/upload/c\_fill,q\_auto,c\_fill,f\_auto,w\_640,h\_480/v1/uk/dishes/280808/e9e06dba9a7170458dfe25a5ade85a63](<https://just-eat-prod-eu-res.cloudinary.com/image/upload/c_fill,q_auto,c_fill,f_auto,w_640,h_480/v1/uk/dishes/280808/e9e06dba9a7170458dfe25a5ade85a63>)"} | 데미소다 청포도 | KING SAMGYEOP | 데미소다 청포도 | \[\{"name": "Drinks", "dimension": "beverage", "category\_id": "beverage\.drinks"}\] | \{"basis": "source\_menu\_section", "source\_labels": \["Carbonated Drinks 탄산음료"\], "mapping\_status": "mapped", "unmapped\_labels": \[\], "taxonomy\_version": "1\.0"} | 2\.77 | GBP |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| media | jsonb |
| item\_name | text |
| venue\_name | text |
| description | text |
| categories | jsonb |
| category\_context | jsonb |
| base\_price | double precision |
| currency | text |
| availability | jsonb |
| variant | jsonb |
| customization | jsonb |
| price\_details | jsonb |
| app\_name | text |
| source\_url | text |
| canonical\_venue\_id | text |

## London delivery app venues and menus / venues

75,595 total rows · 50 sampled · Output revision 5
Published: 2026-11-08T17:42:33.650984Z · Producing pipeline version: 38

[CSV sample](outputs/7f457be47ed7/venues-bc318ecbb352/sample.csv) · [JSON sample](outputs/7f457be47ed7/venues-bc318ecbb352/sample.json) · [Schema](outputs/7f457be47ed7/venues-bc318ecbb352/schema.json)

| venue\_name | app\_name | source\_url | categories | location | rating | delivery | hours |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Village Vanguard \- Stratford | Deliveroo | [https://deliveroo\.co\.uk/menu/london/stratford/village\-vanguard?utm\_campaign=organic&amp;utm\_medium=referrer&amp;utm\_source=menu\_share](<https://deliveroo.co.uk/menu/london/stratford/village-vanguard?utm_campaign=organic&amp;utm_medium=referrer&amp;utm_source=menu_share>) | \[\{"name": "Burgers", "dimension": "food\_type", "category\_id": "food\_type\.burgers"}, \{"name": "Vegan Options", "dimension": "venue\_attribute", "category\_id": "venue\_attribute\.vegan\_options"}, \{"name": "Halal Options", "dimension": "venue\_attribute", "category\_id": "venue\_attribute\.halal\_options"}\] | \{"address": "1 Liberty Bridge Road, London, E201AS", "latitude": 51\.54718984, "postcode": "E20 1AS", "longitude": \-0\.007602731864, "postcode\_basis": "parsed\_address", "postcode\_status": "complete", "source\_postcode": null} | \{"count": \{"value": null, "qualifier": "not\_provided", "source\_text": null}, "value": null, "status": "not\_provided", "scale\_max": null, "scale\_status": "not\_verified"} | \{"eta": \{"status": "not\_a\_delivery\_quote", "max\_minutes": null, "min\_minutes": null}, "fee": \{"amount": null, "status": "not\_a\_delivery\_quote", "currency": "GBP"}, "available": null, "source\_data": \{"pickup\_context\_source\_data": \{"eta": \{"status": "not\_provided", "max\_minutes": null, "min\_minutes": null}, "fee": \{"bands": null, "amount": null, "status": "not\_collected", "currency": "GBP"}, "available": false, "source\_data": \{"header\_lines": \["Burgers", "·", "Vegan Friendly", "Halal", "1\.40 miles away", "Opens at 17:00", "Info", "Map, allergens and hygiene rating"\]}, "minimum\_order": \{"amount": null, "status": "not\_collected", "currency": "GBP"}}}, "minimum\_order": \{"amount": null, "status": "not\_a\_delivery\_quote", "currency": "GBP"}} | \{"status": "partial", "schedule": \[\], "current\_notice": "Opens at 17:00", "delivery\_date\_schedule": \[\]} |
| Bagel Bite | Uber Eats | [https://www\.ubereats\.com/store/bagel\-bite/xGm4I0H\-TAmxsMF1fsP2Pg](<https://www.ubereats.com/store/bagel-bite/xGm4I0H-TAmxsMF1fsP2Pg>) | \[\{"name": "Burgers", "dimension": "food\_type", "category\_id": "food\_type\.burgers"}, \{"name": "American", "dimension": "cuisine", "category\_id": "cuisine\.american"}, \{"name": "Sandwiches", "dimension": "food\_type", "category\_id": "food\_type\.sandwiches"}\] | \{"address": "22 Shepherds Bush Green, London, England W12 8PH", "latitude": 51\.50396684461972, "postcode": "W12 8PH", "longitude": \-0\.21901097273648307, "postcode\_basis": "source\_field", "postcode\_status": "complete", "source\_postcode": "W12 8PH"} | \{"count": \{"value": null, "qualifier": "not\_provided", "source\_text": null}, "value": null, "status": "not\_provided", "scale\_max": null, "scale\_status": "not\_verified"} | \{"eta": \{"status": "observed", "max\_minutes": 82, "min\_minutes": 70}, "fee": \{"bands": null, "amount": null, "status": "not\_collected", "currency": "GBP"}, "available": false, "source\_data": \{}, "minimum\_order": \{"amount": null, "status": "not\_collected", "currency": "GBP"}} | \{"status": "observed", "schedule": \[\{"days": \["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"\], "periods": \[\{"opens": "00:00", "closes": "23:59"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Every Day", "sectionHours": \[\{"endTime": 1439, "startTime": 0, "overridingHoursLabel": "Open 24 Hours"}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}\], "current\_notice": null, "delivery\_date\_schedule": \[\]} |
| A Toca Restaurant | Uber Eats | [https://www\.ubereats\.com/store/a\-toca\-restaurant/8A0YKCLtR1OsNfH\-TSRknA](<https://www.ubereats.com/store/a-toca-restaurant/8A0YKCLtR1OsNfH-TSRknA>) | \[\{"name": "Seafood", "dimension": "food\_type", "category\_id": "food\_type\.seafood"}, \{"name": "Chicken", "dimension": "food\_type", "category\_id": "food\_type\.chicken"}\] | \{"address": "341 Wandsworth Road, Vauxhall, EMEA SW8 2JH", "latitude": 51\.4753869, "postcode": "SW8 2JH", "longitude": \-0\.1312673, "postcode\_basis": "source\_field", "postcode\_status": "complete", "source\_postcode": "SW8 2JH"} | \{"count": \{"value": 1000, "qualifier": "lower\_bound", "source\_text": "1,000\+"}, "value": 4\.538043478260866, "status": "observed", "scale\_max": null, "scale\_status": "not\_verified"} | \{"eta": \{"status": "observed", "max\_minutes": 96, "min\_minutes": 84}, "fee": \{"bands": null, "amount": null, "status": "not\_collected", "currency": "GBP"}, "available": false, "source\_data": \{}, "minimum\_order": \{"amount": null, "status": "not\_collected", "currency": "GBP"}} | \{"status": "observed", "schedule": \[\{"days": \["sunday"\], "periods": \[\{"opens": "12:00", "closes": "22:00"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Sunday", "sectionHours": \[\{"title": "Menu", "endTime": 1320, "startTime": 720}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}, \{"days": \["monday", "tuesday", "wednesday", "thursday", "friday"\], "periods": \[\{"opens": "12:00", "closes": "22:00"}, \{"opens": "08:00", "closes": "15:00"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Monday \- Friday", "sectionHours": \[\{"title": "Menu", "endTime": 1320, "startTime": 720}, \{"title": "Breakfast Menu", "endTime": 900, "startTime": 480}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}, \{"days": \["saturday"\], "periods": \[\{"opens": "12:00", "closes": "22:00"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Saturday", "sectionHours": \[\{"title": "Menu", "endTime": 1320, "startTime": 720}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}\], "current\_notice": null, "delivery\_date\_schedule": \[\{"date": "2026\-11\-07", "openHours": \[\{"endTime": 1335, "startTime": 1020, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-08", "openHours": \[\{"endTime": 1335, "startTime": 780, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-09", "openHours": \[\{"endTime": 1335, "startTime": 540, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-10", "openHours": \[\{"endTime": 1335, "startTime": 540, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-11", "openHours": \[\{"endTime": 1335, "startTime": 540, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-12", "openHours": \[\{"endTime": 1335, "startTime": 540, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-13", "openHours": \[\{"endTime": 1335, "startTime": 540, "incrementStep": 15, "durationOffset": 30}\]}\]} |
| Caloroso Bakery \(ex Pizza Maria\) | Uber Eats | [https://www\.ubereats\.com/store/caloroso\-bakery\-ex\-pizza\-maria/gawaeuQrTZuLMiqaYztvkA](<https://www.ubereats.com/store/caloroso-bakery-ex-pizza-maria/gawaeuQrTZuLMiqaYztvkA>) | \[\{"name": "American", "dimension": "cuisine", "category\_id": "cuisine\.american"}, \{"name": "Desserts", "dimension": "food\_type", "category\_id": "food\_type\.desserts"}\] | \{"address": "8 Eastbury Road, London, England E6 6", "latitude": 51\.5183953, "postcode": "E6 6", "longitude": 0\.0640257, "postcode\_basis": "source\_field", "postcode\_status": "partial", "source\_postcode": "E6 6"} | \{"count": \{"value": 140, "qualifier": "lower\_bound", "source\_text": "140\+"}, "value": 4\.171003717472117, "status": "observed", "scale\_max": null, "scale\_status": "not\_verified"} | \{"eta": \{"status": "observed", "max\_minutes": 75, "min\_minutes": 62}, "fee": \{"bands": null, "amount": null, "status": "not\_collected", "currency": "GBP"}, "available": false, "source\_data": \{}, "minimum\_order": \{"amount": null, "status": "not\_collected", "currency": "GBP"}} | \{"status": "observed", "schedule": \[\{"days": \["sunday", "monday", "tuesday", "wednesday", "thursday"\], "periods": \[\{"opens": "10:15", "closes": "21:15"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Sunday \- Thursday", "sectionHours": \[\{"endTime": 1275, "startTime": 615}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}, \{"days": \["friday", "saturday"\], "periods": \[\{"opens": "10:15", "closes": "22:15"}\], "timezone": "Europe/London", "source\_data": \{"dayRange": "Friday \- Saturday", "sectionHours": \[\{"endTime": 1335, "startTime": 615}\]}, "service\_type": null, "schedule\_kind": "menu\_section"}\], "current\_notice": null, "delivery\_date\_schedule": \[\{"date": "2026\-11\-08", "openHours": \[\{"endTime": 1290, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-09", "openHours": \[\{"endTime": 1290, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-10", "openHours": \[\{"endTime": 1290, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-11", "openHours": \[\{"endTime": 1290, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-12", "openHours": \[\{"endTime": 1290, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-13", "openHours": \[\{"endTime": 1350, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}, \{"date": "2026\-11\-14", "openHours": \[\{"endTime": 1350, "startTime": 675, "incrementStep": 15, "durationOffset": 30}\]}\]} |
| Wa Yang Yang | Just Eat | [https://www\.just\-eat\.co\.uk/restaurants\-wa\-yang\-yang\-south\-croydon/menu](<https://www.just-eat.co.uk/restaurants-wa-yang-yang-south-croydon/menu>) | \[\{"name": "Chinese", "dimension": "cuisine", "category\_id": "cuisine\.chinese"}, \{"name": "Noodles", "dimension": "food\_type", "category\_id": "food\_type\.noodles"}\] | \{"address": "160 Addington Road", "latitude": 51\.34365, "postcode": "CR2 8LB", "longitude": \-0\.061895, "postcode\_basis": "source\_field", "postcode\_status": "complete", "source\_postcode": "CR2 8LB"} | \{"count": \{"value": 854, "qualifier": "exact", "source\_text": "854"}, "value": 5\.0, "status": "observed", "scale\_max": null, "scale\_status": "not\_verified"} | \{"eta": \{"status": "observed", "max\_minutes": 0, "min\_minutes": 0}, "fee": \{"bands": \[\{"amount": 4\.0, "currency": "GBP", "minimum\_order": 10\.0}\], "amount": 4\.0, "status": "observed", "currency": "GBP"}, "available": false, "source\_data": \{"delivery": \{"Bands": \[\{"Fee": 400, "MinimumAmount": 1000}\], "Currency": "GBP", "MinimumOrderValue": 1000}, "other\_fees": \{"BagFee": null, "ServiceFee": \{"Description": "", "ServiceTypes": \{"Default": \{"Use": "percentage", "Copy": "Service £0\.75 \- £1\.49", "Fixed": null, "Percentage": \{"Percent": 5\.0, "MaxAmount": 149, "MinAmount": 75}}, "Delivery": \{"Use": "percentage", "Copy": "Service £0\.75 \- £1\.49", "Fixed": null, "Percentage": \{"Percent": 5\.0, "MaxAmount": 149, "MinAmount": 75}}, "Collection": \{"Use": "percentage", "Copy": "Service £0\.75 \- £1\.49", "Fixed": null, "Percentage": \{"Percent": 5\.0, "MaxAmount": 149, "MinAmount": 75}}}}, "SmallOrderFee": \{"Copy": "Small order £0\.00 \- £2\.00", "MaxAmount": 200}}}, "minimum\_order": \{"amount": 10\.0, "status": "observed", "currency": "GBP"}} | \{"status": "observed", "schedule": \[\{"days": \["sunday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Sunday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["monday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Monday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["tuesday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Tuesday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["wednesday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Wednesday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["thursday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Thursday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["friday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Friday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["saturday"\], "periods": \[\{"opens": "15:30", "closes": "22:30"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "22:30", "FromLocalTime": "15:30"}\], "DayOfWeek": "Saturday"}, "service\_type": "delivery", "schedule\_kind": "fulfillment"}, \{"days": \["sunday"\], "periods": \[\{"opens": "15:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "15:00"}\], "DayOfWeek": "Sunday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["monday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Monday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["tuesday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Tuesday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["wednesday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Wednesday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["thursday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Thursday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["friday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Friday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}, \{"days": \["saturday"\], "periods": \[\{"opens": "12:00", "closes": "23:00"}\], "timezone": "Europe/London", "source\_data": \{"Times": \[\{"ToLocalTime": "23:00", "FromLocalTime": "12:00"}\], "DayOfWeek": "Saturday"}, "service\_type": "collection", "schedule\_kind": "fulfillment"}\], "current\_notice": null, "delivery\_date\_schedule": \[\]} |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| venue\_name | text |
| app\_name | text |
| source\_url | text |
| categories | jsonb |
| location | jsonb |
| rating | jsonb |
| delivery | jsonb |
| hours | jsonb |
| menu\_counts | jsonb |
| menu\_scope | text |
| collected\_at | text |
| canonical\_venue\_id | text |
| venue\_match | jsonb |

## London delivery app venues and menus / discovery\_coverage

3 total rows · 3 sampled · Output revision 5
Published: 2026-11-08T17:42:33.650984Z · Producing pipeline version: 38

[CSV sample](outputs/7f457be47ed7/discovery-coverage-45fc5a5cf8b5/sample.csv) · [JSON sample](outputs/7f457be47ed7/discovery-coverage-45fc5a5cf8b5/sample.json) · [Schema](outputs/7f457be47ed7/discovery-coverage-45fc5a5cf8b5/schema.json)

| app\_name | area\_count | checked\_at | completed\_searches | coverage\_status | delivery\_venues | distinct\_source\_venues | pages |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Deliveroo | 398 | 2026\-11\-04T17:30:47\.598699\+00:00 | 796 | configured\_delivery\_and\_pickup\_searches\_completed | 24549 | 48734 | 796 |
| Uber Eats | 398 | 2026\-11\-04T17:30:47\.605208\+00:00 | 75471 | configured\_delivery\_and\_pickup\_searches\_completed | 32495 | 32593 | 248454 |
| Just Eat | 398 | 2026\-11\-04T17:30:47\.608260\+00:00 | 796 | configured\_delivery\_and\_pickup\_searches\_completed | 19607 | 20084 | 796 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| app\_name | text |
| area\_count | integer |
| checked\_at | text |
| completed\_searches | integer |
| coverage\_status | text |
| delivery\_venues | integer |
| distinct\_source\_venues | integer |
| pages | integer |
| pickup\_only\_venues | integer |
| pickup\_venues | integer |
| query\_count | integer |
| unresolved\_limitations | jsonb |

## London delivery app venues and menus / unavailable\_listings

13,365 total rows · 50 sampled · Output revision 5
Published: 2026-11-08T17:42:33.650984Z · Producing pipeline version: 38

[CSV sample](outputs/7f457be47ed7/unavailable-listings-88c30793ca77/sample.csv) · [JSON sample](outputs/7f457be47ed7/unavailable-listings-88c30793ca77/sample.json) · [Schema](outputs/7f457be47ed7/unavailable-listings-88c30793ca77/schema.json)

| app\_name | checked\_at | discovery\_record | failed\_stage | london\_membership | menu\_availability\_evidence | source\_error\_code | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Deliveroo | 2026\-11\-04T21:45:53\.424133\+00:00 | \{"app\_name": "Deliveroo", "venue\_id": "162457", "venue\_key": "Deliveroo\|162457", "venue\_name": "Buns", "client\_guid": "ad35e1c9\-f43f\-494c\-93ae\-2ba8c8e02556", "discovery\_mode": "pickup", "search\_context": \{"latitude": 51\.56777, "longitude": \-0\.02938}, "discovery\_audit": \{"pages": 796, "app\_name": "Deliveroo", "area\_count": 398, "checked\_at": "2026\-11\-04T17:30:47\.598699\+00:00", "query\_count": 0, "pickup\_venues": 42413, "coverage\_status": "configured\_delivery\_and\_pickup\_searches\_completed", "delivery\_venues": 24549, "completed\_searches": 796, "pickup\_only\_venues": 24185, "distinct\_source\_venues": 48734, "unresolved\_limitations": \["Location\-conditioned discovery is not an independently verified platform\-wide census\.", "Venue counts precede Greater London boundary filtering\."\]}, "discovered\_in\_areas": \["51\.56777,\-0\.00052", "51\.56777,\-0\.02938", "51\.56777,0\.02834", "51\.58576,\-0\.00052", "51\.58576,\-0\.02938", "51\.58576,\-0\.05824", "51\.58576,0\.02834", "51\.58576,0\.05720", "51\.60374,\-0\.00052", "51\.60374,\-0\.02938", "51\.60374,0\.02834", "51\.60374,0\.05720", "51\.60374,0\.08606", "51\.62173,\-0\.00052", "51\.62173,\-0\.02938", "51\.62173,0\.02834", "51\.63971,\-0\.00052"\], "discovered\_in\_modes": \["pickup"\]} | venue\_details | unverified | None | BRANCH\_DISABLED | disabled |
| Deliveroo | 2026\-11\-05T01:58:00\.581760\+00:00 | \{"app\_name": "Deliveroo", "venue\_id": "310583", "venue\_key": "Deliveroo\|310583", "venue\_name": "Roosters Spot", "client\_guid": "f6305db5\-dd64\-4fd2\-bc4b\-3d14e2b57b50", "discovery\_mode": "pickup", "search\_context": \{"latitude": 51\.56777, "longitude": \-0\.05824}, "discovery\_audit": \{"pages": 796, "app\_name": "Deliveroo", "area\_count": 398, "checked\_at": "2026\-11\-04T17:30:47\.598699\+00:00", "query\_count": 0, "pickup\_venues": 42413, "coverage\_status": "configured\_delivery\_and\_pickup\_searches\_completed", "delivery\_venues": 24549, "completed\_searches": 796, "pickup\_only\_venues": 24185, "distinct\_source\_venues": 48734, "unresolved\_limitations": \["Location\-conditioned discovery is not an independently verified platform\-wide census\.", "Venue counts precede Greater London boundary filtering\."\]}, "discovered\_in\_areas": \["51\.56777,\-0\.00052", "51\.56777,\-0\.02938", "51\.56777,\-0\.05824", "51\.58576,\-0\.00052", "51\.58576,\-0\.02938", "51\.58576,\-0\.05824", "51\.58576,0\.02834", "51\.60374,\-0\.00052", "51\.60374,\-0\.02938", "51\.60374,0\.02834", "51\.60374,0\.05720", "51\.62173,\-0\.00052", "51\.62173,\-0\.02938", "51\.62173,0\.02834", "51\.63971,\-0\.00052"\], "discovered\_in\_modes": \["pickup"\]} | venue\_details | unverified | None | BRANCH\_DISABLED | disabled |
| Deliveroo | 2026\-11\-05T11:10:06\.436128\+00:00 | \{"app\_name": "Deliveroo", "venue\_id": "657", "venue\_key": "Deliveroo\|657", "venue\_name": "Mazar", "client\_guid": "bed46367\-2a31\-4e81\-81ac\-732ffa84248f", "discovery\_mode": "pickup", "search\_context": \{"latitude": 51\.459856, "longitude": \-0\.20254}, "discovery\_audit": \{"pages": 796, "app\_name": "Deliveroo", "area\_count": 398, "checked\_at": "2026\-11\-04T17:30:47\.598699\+00:00", "query\_count": 0, "pickup\_venues": 42413, "coverage\_status": "configured\_delivery\_and\_pickup\_searches\_completed", "delivery\_venues": 24549, "completed\_searches": 796, "pickup\_only\_venues": 24185, "distinct\_source\_venues": 48734, "unresolved\_limitations": \["Location\-conditioned discovery is not an independently verified platform\-wide census\.", "Venue counts precede Greater London boundary filtering\."\]}, "discovered\_in\_areas": \["51\.45986,\-0\.14482", "51\.45986,\-0\.17368", "51\.45986,\-0\.20254", "51\.47784,\-0\.14482", "51\.47784,\-0\.17368", "51\.47784,\-0\.20254", "51\.49583,\-0\.17368"\], "discovered\_in\_modes": \["pickup"\]} | venue\_details | unverified | None | BRANCH\_DISABLED | disabled |
| Deliveroo | 2026\-11\-05T12:20:43\.950155\+00:00 | \{"app\_name": "Deliveroo", "venue\_id": "694120", "venue\_key": "Deliveroo\|694120", "venue\_name": " 2Love Tea and Coffee House", "client\_guid": "54ccb953\-1853\-45a2\-98fb\-0a86a3cc2c07", "discovery\_mode": "pickup", "search\_context": \{"latitude": 51\.441871, "longitude": \-0\.20254}, "discovery\_audit": \{"pages": 796, "app\_name": "Deliveroo", "area\_count": 398, "checked\_at": "2026\-11\-04T17:30:47\.598699\+00:00", "query\_count": 0, "pickup\_venues": 42413, "coverage\_status": "configured\_delivery\_and\_pickup\_searches\_completed", "delivery\_venues": 24549, "completed\_searches": 796, "pickup\_only\_venues": 24185, "distinct\_source\_venues": 48734, "unresolved\_limitations": \["Location\-conditioned discovery is not an independently verified platform\-wide census\.", "Venue counts precede Greater London boundary filtering\."\]}, "discovered\_in\_areas": \["51\.44187,\-0\.14482", "51\.44187,\-0\.17368", "51\.44187,\-0\.20254", "51\.45986,\-0\.14482", "51\.45986,\-0\.17368", "51\.45986,\-0\.20254", "51\.47784,\-0\.14482", "51\.47784,\-0\.17368"\], "discovered\_in\_modes": \["pickup"\]} | venue\_details | unverified | None | BRANCH\_DISABLED | disabled |
| Deliveroo | 2026\-11\-05T08:29:13\.963105\+00:00 | \{"app\_name": "Deliveroo", "venue\_id": "56223", "venue\_key": "Deliveroo\|56223", "venue\_name": "DoDough Pizza", "client\_guid": "5abb6522\-bb45\-46dd\-89df\-31af80ef2d92", "discovery\_mode": "pickup", "search\_context": \{"latitude": 51\.621727, "longitude": \-0\.28912}, "discovery\_audit": \{"pages": 796, "app\_name": "Deliveroo", "area\_count": 398, "checked\_at": "2026\-11\-04T17:30:47\.598699\+00:00", "query\_count": 0, "pickup\_venues": 42413, "coverage\_status": "configured\_delivery\_and\_pickup\_searches\_completed", "delivery\_venues": 24549, "completed\_searches": 796, "pickup\_only\_venues": 24185, "distinct\_source\_venues": 48734, "unresolved\_limitations": \["Location\-conditioned discovery is not an independently verified platform\-wide census\.", "Venue counts precede Greater London boundary filtering\."\]}, "discovered\_in\_areas": \["51\.62173,\-0\.17368", "51\.62173,\-0\.20254", "51\.62173,\-0\.23140", "51\.62173,\-0\.26026", "51\.62173,\-0\.28912", "51\.63971,\-0\.14482", "51\.63971,\-0\.17368", "51\.63971,\-0\.23140", "51\.63971,\-0\.26026", "51\.65770,\-0\.11596", "51\.65770,\-0\.14482", "51\.65770,\-0\.17368", "51\.65770,\-0\.20254", "51\.67568,\-0\.14482"\], "discovered\_in\_modes": \["pickup"\]} | venue\_details | unverified | None | BRANCH\_DISABLED | disabled |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| app\_name | text |
| checked\_at | text |
| discovery\_record | jsonb |
| failed\_stage | text |
| london\_membership | text |
| menu\_availability\_evidence | text |
| source\_error\_code | text |
| status | text |
| venue\_id | text |
| venue\_key | text |
| venue\_name | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["venue#95;inventory#95;input"]
  n1["discovered#95;inventory#95;input"]
  n2["identity#95;registry"]
  n3["london#95;boundary"]
  n4["discovery#95;queries#95;input"]
  n5["search#95;areas"]
  n6["areas"]
  n7["discover"]
  n8["search#95;jobs"]
  n9["search#95;queries"]
  n10["retain#95;discovery#95;results"]
  n11["discovery#95;batches"]
  n12["summarize#95;discovery#95;batch"]
  n13["discovered#95;inventory"]
  n14["inventory#95;plan"]
  n15["venue#95;details"]
  n16["venue#95;inventory"]
  n17["menu#95;plan"]
  n18["menus"]
  n19["publication#95;plan"]
  n20["venues#95;rows"]
  n21["venues"]
  n22["menu#95;items#95;rows"]
  n23["menu#95;items"]
  n24["master#95;categories#95;rows"]
  n25["master#95;categories"]
  n26["category#95;mappings#95;rows"]
  n27["category#95;mappings"]
  n28["source#95;coverage#95;rows"]
  n29["source#95;coverage"]
  n30["discovery#95;coverage#95;rows"]
  n31["discovery#95;coverage"]
  n32["unavailable#95;listings#95;rows"]
  n33["unavailable#95;listings"]
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
  n14 --> n15
  n15 --> n16
  n16 --> n17
  n17 --> n18
  n18 --> n19
  n20 --> n21
  n22 --> n23
  n24 --> n25
  n26 --> n27
  n28 --> n29
  n30 --> n31
  n32 --> n33
  n0 --> n6
  n1 --> n6
  n2 --> n6
  n3 --> n6
  n4 --> n6
  n5 --> n6
  n19 --> n26
  n19 --> n30
  n19 --> n24
  n19 --> n22
  n19 --> n28
  n19 --> n32
  n19 --> n20
  n5 --> n6
  n4 --> n8
  n1 --> n13
  n4 --> n13
  n3 --> n15
  n2 --> n16
  n0 --> n16
  n3 --> n18
```

- **venue\_inventory\_input**: Optional saved London venue inventory for resuming menus\.
- **discovered\_inventory\_input**: Optional saved discovery stage for resuming venue work\.
- **identity\_registry**: Previously published venue identities to preserve across refreshes\.
- **london\_boundary**: Greater London Authority geographic boundary\.
- **discovery\_queries\_input**: Optional saved discovery query worklist for resuming or rechecking source discovery without repeating area searches\.
- **search\_areas**: Overlapping Greater London search locations\.
- **areas**: Prepare overlapping searches across the Greater London boundary for all three apps\.
- **discover**: Collect each area from the app APIs, following Uber browse pagination and retaining search coverage evidence\.
- **search\_jobs**: Expand all source\-provided restaurant categories into independently resumable Uber search jobs\.
- **search\_queries**: Checkpoint each restaurant\-category search independently and exhaust its native pagination\.
- **retain\_discovery\_results**: Keep each completed search in verified compact storage so combining searches does not load all their payloads at once\.
- **discovery\_batches**: Group saved search references into bounded, ordered recovery units\.
- **summarize\_discovery\_batch**: Combine a small group of saved searches and checkpoint its venue and coverage summary\.
- **discovered\_inventory**: Save the deduplicated app venue IDs and their successful discovery locations before venue detail calls\.
- **inventory\_plan**: Reject limits that would truncate discovered venue detail work\.
- **venue\_details**: Resolve venue addresses and coordinates without collecting menus, keeping only venues inside Greater London\.
- **venue\_inventory**: Save the full discovered London venue inventory with conservative, stable cross\-app venue identities before menus begin\.
- **menu\_plan**: Require the complete saved inventory before menu collection; reject truncating run limits\.
- **menus**: Collect and normalize every saved venue menu independently, preserving completed venue work for recovery\.
- **publication\_plan**: Stream completed records to their output tables; validate global completeness using coverage totals before publication\.
- **venues\_rows**: Publish each normalized venues record without collecting the whole table in memory\.
- **venues**: Venues with consistent shared definitions\.
- **menu\_items\_rows**: Publish each normalized menu\_items record without collecting the whole table in memory\.
- **menu\_items**: Menu items with consistent shared definitions\.
- **master\_categories\_rows**: Publish master categories from the unified snapshot\.
- **master\_categories**: Master categories with consistent shared definitions\.
- **category\_mappings\_rows**: Publish category mappings from the unified snapshot\.
- **category\_mappings**: Category mappings with consistent shared definitions\.
- **source\_coverage\_rows**: Publish source coverage from the unified snapshot\.
- **source\_coverage**: Source coverage with consistent shared definitions\.
- **discovery\_coverage\_rows**: Publish discovery coverage and pickup\-only additions for each app\.
- **discovery\_coverage**: Geographic and fulfillment\-mode discovery checks, with residual uncertainty\.
- **unavailable\_listings\_rows**: Keep exact source\-disabled listings and their discovery evidence separately from usable venues and menus\.
- **unavailable\_listings**: Listings explicitly disabled by Deliveroo, with retained discovery facts and missing\-location status\.

## Version history

- 2026-11-01T12:34:59.589042Z: v1: Added a London venue and menu collection across Deliveroo, Uber Eats and Just Eat using their Android app services\. The saved workbook separates restaurant details from GBP menu prices and available choices\.
- 2026-11-01T13:19:59.013817Z: v2: Unified categories and nested fields across the three apps, with a master dictionary and coverage report\. Refreshes the same saved venues and recovers additional metadata and bundle choices\.
- 2026-11-01T13:26:07.902046Z: v3: Corrects postcode formatting and labels incomplete source postcodes\. Uses a complete postcode from the app address when available\.
- 2026-11-01T14:45:00.394165Z: v4: Adds delivery and pickup discovery across London with resumable stages and shared venue identities\. Publishes discovery coverage checks and structured menus while fixing premature Uber search termination\.
- 2026-11-01T17:03:46.644320Z: v5: Temporary Uber Eats connection failures are retried before an update stops, giving slow responses more time to finish\. Required searches and saved data remain unchanged\.
- 2026-11-01T18:15:31.046918Z: v6: Uber Eats category searches retrieve larger cumulative batches, reducing repeated downloads while retaining selected locations, modes and categories\. Completed searches remain reusable when resuming\.
- 2026-11-02T08:52:11.892486Z: v7: Temporary Uber Eats request timeouts now use the same limited retries as other temporary connection failures\. Completed searches remain reusable\.
- 2026-11-02T20:28:41.120502Z: v8: Store new discovery results more compactly without dropping venue details, and keep earlier saved searches compatible with recovery\.
- 2026-11-04T03:25:24.821853Z: v9: Combines saved search results in smaller verified pieces to reduce memory use\. Completed searches and all venue information remain reusable\.
- 2026-11-04T12:20:06.673425Z: v10: Combine saved searches in small recoverable groups and tolerate temporary read timeouts, preserving venue identities and coverage\.
- 2026-11-04T17:10:45.624506Z: v11: Restore coverage verification when resuming saved search summaries without the original search count\.
- 2026-11-04T19:53:20.545355Z: v12: Keep explicitly disabled Deliveroo listings in a separate table and continue collecting available venues and menus\.
- 2026-11-04T20:02:33.756814Z: v13: Allow losslessly saved inventory batches to resume venue collection without repeating searches\.
- 2026-11-04T20:11:55.980479Z: v14: Slow Deliveroo requests and honor cooldowns so temporary rate limits do not immediately stop collection\.
- 2026-11-04T20:24:44.339826Z: v15: Keep explicitly missing Deliveroo listings separately alongside disabled listings, preserving their distinct statuses\.
- 2026-11-05T17:45:17.407708Z: v16: Fixed Just Eat menu links whose letter case differs from the menu server, while retaining restaurant identity checks and saved progress\.
- 2026-11-05T17:53:45.838548Z: v17: Just Eat listings with changed menu links can now be resolved using their exact restaurant identity, retaining original discovery records and saved progress\.
- 2026-11-05T21:14:41.561544Z: v18: Explicitly disabled Deliveroo menus with no items are now retained separately under the agreed policy\. Closed restaurants with usable menus continue to be collected\.
- 2026-11-05T21:27:56.614119Z: v19: Deliveroo menus with incomplete customization references now use verified item details to recover current options without dropping dishes\.
- 2026-11-05T21:38:55.842841Z: v20: Uber Eats promotional prices now retain the displayed price and original price separately, including percentage discounts that return fractional pennies\.
- 2026-11-05T21:50:08.996999Z: v21: Items that Uber Eats labels “Priced by add\-ons” are retained with explicit option\-dependent pricing, instead of stopping menu collection\.
- 2026-11-05T22:07:35.744283Z: v22: Uber items with different prices on breakfast and lunch menus now retain both prices as named menu variants, including their displayed menu hours\.
- 2026-11-05T22:43:03.531961Z: v23: Uber listings explicitly marked inactive are retained in the unavailable\-listings table so the remaining menus can continue\.
- 2026-11-05T22:59:25.603583Z: v24: Explicitly disabled Deliveroo menus containing only add\-ons are kept in the unavailable\-listings table\. Closed restaurants with usable dishes remain included\.
- 2026-11-05T23:39:57.132162Z: v25: Uber menus now collect successfully when optional restaurant categories are blank\.
- 2026-11-06T09:17:30.982104Z: v26: Uber listings explicitly reporting every item out of stock are retained separately while other menus continue\.
- 2026-11-06T09:27:21.004964Z: v27: Menus retain usable dishes and available choices when Deliveroo omits a nested customization definition, with missing details flagged for review\.
- 2026-11-06T09:38:09.322034Z: v28: Listings with conflicting London locations are retained separately for review, including their returned menus, so collection can continue\.
- 2026-11-06T13:40:59.605506Z: v29: Record Deliveroo menus containing only unavailable add\-on choices separately for the final review, while continuing usable menus\.
- 2026-11-06T15:29:35.315098Z: v30: Keep menus confirmed empty in both delivery and pickup separately for the final review, allowing other venues to continue\. Preserve usable menus even when the restaurant is closed\.
- 2026-11-06T20:28:50.584919Z: v31: Keep Just Eat empty menus separately when delivery and collection are both explicitly temporarily offline, so other venues can continue\.
- 2026-11-06T23:25:35.750206Z: v32: Retain explicitly out\-of\-stock Uber menus for the final review even when the venue is still marked open for orders\.
- 2026-11-07T13:12:58.390199Z: v33: Keep Just Eat listings with only deal add\-ons and no menu dishes separately for the final availability review, allowing other menus to continue\.
- 2026-11-07T15:08:31.665670Z: v34: Keep Just Eat listings with explicitly empty catalogs and no service hours separately for the final availability review, allowing other menus to continue\.
- 2026-11-07T19:36:30.088282Z: v35: Keep stores that Uber explicitly reports as missing in the unavailable\-listings table, preserving the source explanation while other menus continue\.
- 2026-11-08T00:01:12.846132Z: v36: Support Uber menus that use sections as categories, keeping every item, price and original category reference\.
- 2026-11-08T00:43:33.625570Z: v37: Retain source\-confirmed unavailable negative\-price entries for review while preserving menu identity checks and usable dishes\.
- 2026-11-08T04:55:31.391847Z: v38: Publish completed menu records through separate output branches without loading the whole menu collection into one check\.

## Recorded repairs

- 2026-11-01T16:08:29.167419Z: no change
- 2026-11-01T16:09:09.679814Z: repaired
- 2026-11-07T13:08:52.603247Z: no change
- 2026-11-07T13:13:13.741406Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/london-delivery-app-venues-and-menus-d603c7022886?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
