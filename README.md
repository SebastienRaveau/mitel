# mitel
Correction of Mitel product security advisory 17-0001

Not to [beat a dead horse](https://www.reuters.com/legal/litigation/telecom-company-mitel-files-bankruptcy-cut-1-bln-debt-2025-03-10/) but as part of bouncing back from [Imposter Syndrome](https://cyber.uk/imposter/) rock bottom I would like to make amends for at least some of the times that I have been too humble for my own good regarding amazing security feats over the past three decades.

One such instance is when Mitel, in their defense, offered to credit me by name but I hid behind my employer at the time even though I was responsible for 100% of the effort, in my spare time even: "[Credit is given to BAE Systems](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-17-0001)".

Part of me now wishes that I had seized the opportunity to get the prestige of a CVE in my name, of course, but that's not the point: Mitel scandalously downplayed the impact of encouraging all their corporate customers and in turn all the employees thereof, to make their devices trust certificates issued by a private key hardcoded in the infinite copies of the software they published.

In other words, many companies' entire security (everything relying on X.509 meaning all Public Key Infrastructures except PGP and SSH: Active Directory, IPsec, HTTPS and all sorts of SSL/TLS, etc) was nullified by Mitel VoIP deployments, and I am intentionally not limiting this to Information Security since Physical Security is now often managed by computers which would have been made vulnerable too. See how far your imagination takes you with the handful of screenshots I took at the time:
