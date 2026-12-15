# Toolmoz calculator embeds

Add a working calculator to a web page with one HTML iframe. These three examples use [Toolmoz](https://toolmoz.com/) and plain HTML. No package installation or API key is needed.

Download [index.html](index.html) and open it in your browser while online. Expand **Show embed HTML** under a calculator to copy its code. The examples use the live Toolmoz service.

| Example | What to try | Expected result |
| --- | --- | --- |
| [Percentage change](https://toolmoz.com/tools/percentage-change/#old=80&new=100&v=1) | Increase 80 to 100, then reverse the figures | +25% one way and −20% the other |
| [Unit price](https://toolmoz.com/tools/unit-price/#priceA=3.5&quantityA=500&priceB=5&quantityB=750&basis=100&v=1) | Compare 500 g for £3.50 with 750 g for £5 | The second costs about 67p per 100 g, compared with 70p for the first |
| [Area](https://toolmoz.com/tools/area-converter/#amount=2&from=acre&to=ha&v=1) | Convert two international acres to hectares | About 0.8094 ha |

## Start with a fixed height

```html
<iframe
  title="Percentage change calculator from Toolmoz"
  src="https://toolmoz.com/embed/percentage-change/?theme=auto#old=80&amp;new=100&amp;v=1"
  width="100%" height="680" style="border:0"
  loading="lazy" referrerpolicy="origin"
  sandbox="allow-scripts allow-same-origin allow-forms allow-popups allow-popups-to-escape-sandbox">
</iframe>
```

Change the values after the hash to set the starting numbers. Use only public examples because anyone who can read your page can see the values. Keep the version parameter. The theme follows the reader’s device. Use `?theme=dark` to force dark mode or remove the query string for light mode.

## Let the frame fit its content

The first script in [index.html](index.html) handles height messages from the embedded calculators. Place it before the frames. It checks the sender’s origin, matches the specific window and calculator, and limits the height. The second script only displays copyable HTML and can be omitted.

If your website restricts embedded content, ask the site administrator whether frames from https://toolmoz.com are allowed. Always give readers a direct link to the full calculator as a fallback.

See the [developer guide](https://toolmoz.com/developers/) for more ways to integrate the tools and the [accuracy page](https://toolmoz.com/accuracy/) for information about checks and limitations.
