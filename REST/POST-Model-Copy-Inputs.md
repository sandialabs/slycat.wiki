### POST /workers/(wid)/model/copy-model-inputs

Accepts: application/json

Returns: application/json

Description: Copies the input artifacts from another model into this one.

Preconditions: Both models must be part of the same project.

Sample request:

    {
      "mid" : "0bfb94cba9654faf904b6fe8b2aab603"
    }

