public partial class ComplexSchedule:DirectRouteModel

  {   

    public long Month { get; set; }

    public ComplexRoute[] ComplexRoutes { get; set; }

  }



  public partial class ComplexRoute

  {
    public long Stops { get; set; }

    public RoutePart[] RouteParts { get; set; }

  }



  public partial class RoutePart
  {

    public string AirportFrom { get; set; }

    public string AirportFromName { get; set; }

    public string AirportTo { get; set; }

    public string AirportToName { get; set; }

    public DateTimeOffset Date { get; set; }

    public Flight[] Flights { get; set; }

    public long? PartNumber { get; set; }

    public DateTimeOffset? TimeBeforeFlight { get; set; }

  }
 