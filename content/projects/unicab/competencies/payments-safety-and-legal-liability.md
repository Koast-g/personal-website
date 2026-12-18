---
title: "Payments, safety, and legal liability"
kind: "UniCab, CSC-324, Advanced, Design"
artifact: "sources"
# The sources under the text (_partials/visuals/sources.html), one per line,
# in the order of the reference list. `cite` may use *italics*, as APA style
# asks for the titles of reports and web pages.
sources:
  - cite: "General Definitions, 31 C.F.R. § 1010.100 (2026)."
    url: "https://www.ecfr.gov/current/title-31/subtitle-B/chapter-X/part-1010/section-1010.100"
  - cite: "Internal Revenue Service. (2025). *Travel, gift, and car expenses* (Publication 463). U.S. Department of the Treasury."
    url: "https://www.irs.gov/publications/p463"
  - cite: "Iowa Code ch. 321N (2026)."
    url: "https://www.legis.iowa.gov/docs/code/2026/321N.html"
  - cite: "Iowa Department of Transportation. (n.d.). *Paid rideshare*."
    url: "https://iowadot.gov/motor-carriers/paid-rideshare"
  - cite: "Iowa Insurance Division. (n.d.). *Auto insurance*."
    url: "https://iid.iowa.gov/consumers/insurance/auto"
  - cite: "Uniform Money Transmission Modernization Act, Iowa Code ch. 533C (2026)."
    url: "https://www.legis.iowa.gov/docs/code/2026/533C.html"
---

In the planning phase, our original vision for UniCab was a platform where students could make money by offering rides while helping other students save money on longer trips away from campus. As development went on, we realized that the way payments were arranged could affect how the service was regulated and who might be responsible if something went wrong. Together, we decided to remove prices and payment functionality and to leave the exchange of money to riders and drivers. This reduced our direct involvement in transactions, but it raised a significant concern among potential users: students should know what a ride is expected to cost before they request it. Here I consider whether UniCab should remain a cost-sharing carpool platform, or eventually set a price for each ride and even add an in-app payment system.

First, we need to consider whether UniCab could be treated as a transportation network company (TNC). Iowa Code §321N.1 defines a TNC as an entity that uses a digital network to connect riders with drivers who provide prearranged rides, and a prearranged ride does not include a "shared expense carpool or vanpool arrangement." In other words, reimbursing a driver for fuel, tolls, or parking appears to be different from allowing drivers to set fares and make a profit. However, the law doesn't define what counts as a shared expense. Leaving prices out of our app does not guarantee that it will legally be considered a cost-sharing service: regulators would likely look at how the app actually works and how users interact on it, so our deployment and fee model may need legal review.

If our app were considered a TNC, we would have to obtain a permit from the Iowa DOT: the statute sets a $5,000 application fee and makes permits valid for one year. We would have to collect driver and vehicle information, make sure every driver has a valid license, review each driver's driving history, run local and national criminal background checks, enforce a zero-tolerance drug and alcohol policy, and keep records of rides and drivers for at least six years. Age is another important factor: drivers must be at least 19 years old.

Furthermore, Iowa requires TNC drivers to be covered by insurance (their own, the company's, or both) of at least $50,000/$100,000/$25,000 (injury to one person, injury to two or more people, and property damage, per accident) while they are logged into the app and available to accept rides, and $1 million from the moment they accept a ride until the last rider gets out. Regular car insurance may not cover accidents that happen while driving for a paid service. Even if the app only lets users share costs, drivers should check with their insurance providers to make sure they are covered. Right now, UniCab only asks for a Grinnell email address, which doesn't guarantee that a driver has a valid license or proper insurance.

Handling payments within our app creates another layer of challenges. Under Iowa Code chapter 533C, receiving money in order to transmit it to someone else counts as money transmission, which requires a license unless an exemption applies. Federal rules also regulate these kinds of transactions, though some arrangements may qualify for an exemption.

If UniCab were to use an established third-party payment provider, such as Stripe or PayPal, to process transactions, it would reduce our direct handling of funds and sensitive card information; however, it wouldn't automatically exempt the platform from legal requirements. The way payments are transferred and collected still matters. Many sources point out that, before launching a platform with in-app payments, we should have legal counsel review how the payments are arranged. The app should also avoid holding user balances or running its own digital wallet.

Therefore, the easiest way to deploy our app seems to be to keep the current version, which focuses on genuine cost-sharing, but to show the expected contribution before a rider requests a seat. The amount should represent an estimated share of the trip's expenses, not a fare, and it definitely should not include a profit margin or a platform commission. We will keep encouraging students to handle payments between themselves. According to IRS guidance, payments from passengers in a nonprofit carpool are treated as reimbursements of the driver's expenses, while payments from a carpool run for profit must be included in income. Showing the expected contribution in advance also helps students make financially informed decisions. If UniCab later lets drivers earn money or adds in-app payment processing, we should first review the legal requirements for TNCs, insurance, and payment processing, and it probably wouldn't be a bad idea to consult legal counsel.
