# Hishab, a calculator with a paper tape

A shop-counter calculator for the browser. Plain HTML, CSS and JavaScript, no build step.

**Live:** https://shahriar-evan.github.io/Calculator-App/

- Every result prints on a paper tape. Click a line to use it again, copy it, print it or tear it off
- Shop-style percentages: `200 + 10%` is `220`
- Scientific keys, memory, degrees or radians, editable sums with a live answer
- Lakh and crore or million and billion, with the amount in words
- Units, including decimal, katha, bigha and bhori
- Money in 24 currencies with daily rates from [ExchangeRate-API](https://www.exchangerate-api.com)
- Full keyboard support, works offline, installs on a phone

`engine.js` holds the parser. It does not use `eval`, so only calculations can run.
