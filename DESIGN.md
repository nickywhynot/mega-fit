# MegaFit Tuapse concept

Created 7 December 2026. A presentation concept, separate from the operating club website. Static HTML/CSS/JavaScript, no build dependencies, no collected visitor data.

## Direction

Preserve MegaFit's red identity and actual red-and-grey equipment. Use an athletic, bright club atmosphere, rather than a black-and-neon gym template. Palette: club red #ca2430, deep red #a51d27, ink #172a35, paper #ffffff, cool grey #f0f3f4, muted #52616a. Oswald Cyrillic for strong display type; Manrope Cyrillic for body and controls. White space, photographic split hero, asymmetric content blocks, compact useful schedule rows. The photo of the club, not a fictional athlete, is the main visual. One subtle arrival animation, reduced-motion support; no automatic carousel.

UI UX Pro Max's gym query suggested an athletic display font and energetic blocks. Its orange/green palette and gamification suggestion are not used because the existing identity and informational task are more relevant. Barlow's lack of Cyrillic coverage in the suggested pairing is avoided with Oswald/Manrope.

## Layout sketch

Header: wordmark | directions / cards / schedule / club | guest visit
Hero: large heading + two actions | real club photo
Facts strip: 800 m2 / gym / group classes / Tuapse
Directions: selector + explanatory panel | relevant photograph
Cards: category tabs + comparable prices + published-source note
Schedule: weekday tabs + adult/children filter + session rows
Club: photo gallery + route and arrival information
FAQ and contacts

## Verified sources

- https://mega-fit.ru/ — club name, 800 m2, phone +7 988 50 100 90, Kirichenko 2, Tuapse. Original images and identity reference.
- https://mega-fit.ru/about/tour.php — actual club photographs. Optimised local WebP assets from this gallery; source mapping in ignored research/used-assets.json.
- https://mega-fit.ru/services/group/ — group programmes and child activities. Current availability must be confirmed by club.
- https://mega-fit.ru/services/personal/ — personal training and reception booking. No invented trainer bios or credentials.
- https://mega-fit.ru/cards/123/ — loyalty price image: one-month unlimited 3300 RUB, three-month 8500 RUB, annual 23500 RUB; morning 2500 RUB, evening 3200 RUB; 6/8/12 visits 2100/2800/3100 RUB. Published price data are explicitly labelled, not a live offer.
- https://mega-fit.ru/cards/90/ — guest visit 450 RUB, weekend 350 RUB. No free trial invented.
- https://mega-fit.ru/cards/freeze.php — three-month freeze 15 days, six-month 30 days, annual 60 days; conditions must be confirmed.
- https://mega-fit.ru/schedule/raspisanie-trenirovok.php — weekly session times transcribed. No durations, coaches, capacity or guaranteed bookability invented. Saturday LFK 16:00; children's fight 17:00/18:30; children's dance Wed/Sat 18:00; karate Mon/Wed/Fri 19:00. All entries show source and require confirmation.
- https://mega-fit.ru/contacts/ — third floor, email megafit_tuapse@mail.ru. Opening hours conflict with guest-visit Sunday conditions, so the concept asks visitors to confirm hours and does not advertise an unverified universal timetable.

## Interactions and limits

Direction selection, tariff selection, schedule day/type filters, accessible details dialogs, photo lightbox with keyboard, mobile navigation, FAQ. Contact action is a real phone link or an explicitly labelled handoff to the official club request form. No fake lead success, reservation or payment. The original form is not modified or submitted by the demo. No analytics, cookies or external font request. Noindex/nofollow while presenting the concept.

## Hosting

GitHub Pages, repository nickywhynot/mega-fit, root of main, .nojekyll. Relative resource paths support the project URL. Domain and original club site are unchanged.
