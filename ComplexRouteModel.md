`public partial class ComplexSchedule`

  `{`

    `[JsonProperty("airportFrom")]`

    `public string AirportFrom { get; set; }`



    `[JsonProperty("airportFromName")]`

    `public string AirportFromName { get; set; }`



    `[JsonProperty("airportTo")]`

    `public string AirportTo { get; set; }`



    `[JsonProperty("airportToName")]`

    `public string AirportToName { get; set; }`



    `[JsonProperty("month")]`

    `public long Month { get; set; }`



    `[JsonProperty("complexRoutes")]`

    `public ComplexRoute[] ComplexRoutes { get; set; }`

  `}`



  `public partial class ComplexRoute`

  `{`

    `[JsonProperty("stops")]`

    `public long Stops { get; set; }`



    `[JsonProperty("routeParts")]`

    `public RoutePart[] RouteParts { get; set; }`

  `}`



  `public partial class RoutePart`

  `{`

    `[JsonProperty("airportFrom")]`

    `public string AirportFrom { get; set; }`



    `[JsonProperty("airportFromName")]`

    `public string AirportFromName { get; set; }`



    `[JsonProperty("airportTo")]`

    `public string AirportTo { get; set; }`



    `[JsonProperty("airportToName")]`

    `public string AirportToName { get; set; }`



    `[JsonProperty("date")]`

    `public DateTimeOffset Date { get; set; }`



    `[JsonProperty("flights")]`

    `public Flight[] Flights { get; set; }`



    `[JsonProperty("partNumber", NullValueHandling = NullValueHandling.Ignore)]`

    `public long? PartNumber { get; set; }`



    `[JsonProperty("timeBeforeFlight")]`

    `public DateTimeOffset? TimeBeforeFlight { get; set; }`

  `}`



  `public partial class Flight`

  `{`

    `[JsonProperty("carrierCode")]`

    `public object CarrierCode { get; set; }`



    `[JsonProperty("number")]`

    `public object Number { get; set; }`



    `[JsonProperty("departureTime")]`

    `public object DepartureTime { get; set; }`



    `[JsonProperty("arrivalTime")]`

    `public object ArrivalTime { get; set; }`



    `[JsonProperty("price")]`

    `public Price Price { get; set; }`



    `[JsonProperty("soldOut")]`

    `public bool SoldOut { get; set; }`

  `}`



  `public partial class Price`

  `{`

    `[JsonProperty("value")]`

    `public long Value { get; set; }`



    `[JsonProperty("valueMainUnit")]`

    `public long ValueMainUnit { get; set; }`



    `[JsonProperty("valueFractionalUnit")]`

    `public long ValueFractionalUnit { get; set; }`



    `[JsonProperty("currencyCode")]`

    `public object CurrencyCode { get; set; }`



    `[JsonProperty("currencySymbol")]`

    `public object CurrencySymbol { get; set; }`

  `}`
