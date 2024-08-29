**NOTE**: This page is bound to be out of date as the websites change.

This page documents the currently available downloaders in `papis`. These are used when running 
```
papis add <some-url>
```
and attempt to gather some information from the web page itself such as

* [**S**] Scraping author and paper information.
* [**B**] Downloading BibTeX citations files.
* [**P**] Downloading PDF (or other) documents for the paper.

Below is a list of current (as of August 2023) list of downloaders. As the websites implement anti-web scraping functionality or just normal interface updates, these downloaders can become out of date at any moment.

Website | Features | Notes
:- | :- | :-
[ACM: Association for Computing Machinery](https://www.acm.org/) | **S** **P** | 
[ACS: American Chemical Society](https://www.acs.org/) | **S** **B** **P** | Broken due to CloudFlare security features
[Annual Reviews](https://www.annualreviews.org/) | **S** **B** **P** | Broken due to CloudFlare security features
[APS: American Physical Society](https://www.aps.org/) | **S** **B** **P** |
[CiteSeerX](https://citeseerx.ist.psu.edu/) | **S** **P** | Broken (search and links do not load)
[Frontiers](https://www.frontiersin.org/) | **S** **B** **P** | ??
[HAL](https://hal.archives-ouvertes.fr/) | **S** **B** | Other Archives Ouvertes websites are also supported
[IEEE: Institute of Electrical and Electronics Engineers](https://www.ieee.org/) | **B** **P** | ??
[IOPscience](https://iopscience.iop.org/) | **S** **B** **P** | Broken due to Radware Captcha
[Project Euclid](https://projecteuclid.org/) | **S** **B** |
[ScienceDirect](https://www.sciencedirect.com/) | **S** | Broken
[Scitation](https://www.scitation.org/) | **B** **P** | Supports AIP and AAPT publications
[Springer](https://link.springer.com/) | **S** **B** **P** |
[Taylor and Francis Online](https://www.tandfonline.com/) | **S** **B** **P** | Broken due to required JavaScript
[Theses.fr](https://theses.fr/) | **B** **P** | ??
[World Scientific](https://www.worldscientific.com/) | **B** **P**

Besides these downloaders, a generic web scraping backend is also provided as the `"fallback"` downloader. This is sufficient for many publishers. It supports getting information from `<meta>` tags in HTML with the formats defined by
* [Google Scholar citation tags](https://scholar.google.com/intl/en/scholar/inclusion.html#indexing)
* [Dublin Core specification](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
* and other custom fields that sometimes appear on websites (curated over time).