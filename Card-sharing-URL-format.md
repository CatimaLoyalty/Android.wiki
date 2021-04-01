In the interest of interoperability, this page documents the URLs generated when sharing a card.

Share URLs are in the following format:
```
https://[hostname]/[path]?[get_parameters]
```

An example share URL is as follows:
```
https://thelastproject.github.io/Catima/share?store=Grocery%20Store&note=Quite%20necessary&balance=150&cardid=dhd&barcodetype=AZTEC&headercolor=-9977996
```

Hostname and path must be any of the following:
- hostname `thelastproject.github.io` and path `/Catima/share` (main)
- hostname `brarcher.github.io` and path `/loyalty-card-locker/share` (for compatibility with https://github.com/brarcher/loyalty-card-locker)

The following GET parameters are supported:

| Key  | Required | Valid values | Explanation |
| ---- | -------- | ------------ | ----------- |
| store | Yes | Any string | Name of the store this card belongs to |
| note | Yes | Any string | An optional note for the end-user |
| cardid | Yes | Any string | The loyalty card ID |
| barcodeid | No | Any string | The value of the loyalty card barcode, if different from the loyalty card ID |
| barcodetype | No | AZTEC, CODABAR, CODE_39, CODE_93, CODE_128, DATA_MATRIX, EAN_8, EAN_13, ITF, MAXICODE, PDF_417, QR_CODE, RSS_14, RSS_EXPANDED, UPC_A | The type of loyalty card barcode used |
| balance | No | Any string value accepted by Java's BigDecimal constructor | The balance available in the loyalty card |
| balancetype | No | Any valid ISO 4217 value or unset for "Points" | The balance currency (USD, EUR, etc.) or "points" |
| expiry | No | Any UNIX timestamp | When the loyalty card expires |
| headercolor | No | A valid Android color value (https://developer.android.com/reference/android/graphics/Color) | The color to use in the header and card background |