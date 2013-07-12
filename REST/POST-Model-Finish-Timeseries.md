### POST /workers/(wid)/model/finish-timeseries

Accepts: application/json

Returns: application/json

Description: Finalize creation of a timeseries.

Precondition: The timeseries must already exist.

Sample request:

    {
      "name" : "MyTimeseries"
    }

