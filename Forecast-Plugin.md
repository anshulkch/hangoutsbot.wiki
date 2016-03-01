Get the current weather forecast for a given location.

# Requirements

* plugins/forecast.py

# Setup

* Forecast.io
  * [Register for an account](https://developer.forecast.io/) in order to get an API key
  * **Important**: You will be able to make 1,000 API requests per day free of charge. I anticipate this will be enough for 99.9% of users. If you do need to make more, enter your credit card information and you will be billed at a rate of $0.0001 per individual API request (or $1 per 10,000 requests) for any API call past the free 1,000.

Store your Forecast.io API key in config.json:
```
"forecast_api_key": "FORECAST_API_KEY"
```

# User Commands

`/bot weather <location>`

* Get `<location>'s` current weather. The `<location>` can be an address, city-state/province pair, zip/postal code or latitude,longitude coordinates. 

`/bot weather`

* Get current weather for the default location of the hangout, if set.

`/bot forecast <location>`

* Get `<location>'s` upcoming 24 hour and week forecast. The `<location>` can be an address, city-state/province pair, zip/postal code or latitude,longitude coordinates. 

`/bot forecast`

* Get the upcoming 24 hour and week forecast for the default location of the hangout, if set.

# Admin Commands

`/bot setweatherlocation <location>`

* Sets the default `<location>` for the hangout. The `<location>` can be an address, city-state/province pair, zip/postal code or latitude,longitude coordinates.