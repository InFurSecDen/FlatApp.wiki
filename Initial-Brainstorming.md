# General Ideas

## Transit

* Train Departure (from Khandallah, Raroa, maybe Wellington if in the CBD?)
* Reminder to buy Monthly Pass (if not away for more than 6 business days) (Residents only)

## Devices/IoT Control (Residents only unless otherwise stated)

* Garage Door
* Carport "distance to wall" indicator
* OCR plate reader -> Who's car is in which carport?
* Door Opening Alerts
    * Bedrooms if owner isn't at home
    * Exterior Doors if nobody is at home
* Hue bulbs (Verified+Present Guests allowed for some lights)
* Pool Table (Present Guests allowed)
* Sonos Speaker (Present Guests allowed)
* Heating Unit (Present Guests allowed read only)
* Burglar Alarm
* Door Bell Alerts (Present Guests allowed)
* Outdoor Weather (Guests allowed)
* Earthquakes (Guests allowed)
* Internet Speed (Verified+Present Guests allowed)

## Chores (Residents only unless otherwise stated)

* Rubbish day reminders
* PO Box notifications
* IOU (Guests can receive, Verified Guests can send and receive, Residents can override other guests)
    * Get other people's bank account deets?
* Flat Bills
    * Get account for flat bills?
* Shopping List
* Powershop

## Guests/Events
* Who's currently home (Residents and Verified + Present Guests only) 
    * _(similar to "Residents can list, view, verify and ban all users" feature?)_
* Events (Verified Guests can see all events without invite)
    * RSVP
    * How far away (location tracking) (Residents can see everyone, Verified Guests can see destination)
* Wi-Fi Provisioning + RADIUS (Verified Guests only)
* Telegram Group/Steam/Discord invite (Verified Guests and Residents only)
* Broadcast Announcements (Residents can send)
    * Can be sent to "Residents only", "Verified Guests + Residents" or "All Guests + Residents"

## Other
* iBeacon triggers Strong Location Auth ("Present Guest/Resident" flag) via BTLE
* QR Code on coffee table
    * Browser link to relevant App Store listing
    * Scan with app to promote to "Verified" Guest
    * `https://app.infursec.furry.nz/download#xxsecretxx`
    * `xxsecretxx` is static at first, might move to HOTP or something later (codes are active until 5 minutes after first scan)
* 2FA Push
* Shared credentials
    * Powershop
    * Netflix
    * Wi-Fi?
* Residents can list, view, verify and ban all users
    * List can also filter by "resident", "verified" or "physically present" flags