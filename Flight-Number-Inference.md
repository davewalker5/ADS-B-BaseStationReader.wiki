## Layered Rules

A set of layered, heuristic rules are used to infer flight numbers from callsigns:

| #   | Layer                                       | Callsign Mapping to Flight IATA Code                                                        |
| --- | ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 1   | Confirmed Mappings                          | A confirmed mapping between callsign and flight number exists                               |
| 2   | Number/Suffix Rules                         | Maps to a set of IATA code digits                                                           |
| 3   | Suffix Delta Rules                          | Maps to a constant "delta" added to the numeric part of the callsign                        |
| 4   | Constant Offset/Prefix and Identity Mapping | Airline has a constant "delta" or constant prefix added to the numeric part of the callsign |
| 5   | Identity Mapping                            | Provided the confidence in the identity mapping is high enough                              |

If multiple rules match for a given callsign, the highest confidence rule is used. If there's a tie or the matches are low-confidence, the mapping should produce no result to avoid the risk of assigning the incorrect flight number.

## Training Data

The starting point for training the model is a set of one or more JSON files containing flight schedule information as follows:

```json
{
	"departures": [
		{
			"number": "BA964",
			"callSign": "BAW964H",
            "airline": {
                "iata": "BA",
                "icao": "BAW"
            }
        }
    ],
    "arrivals": [
        {
			"number": "DL1",
			"callSign": "DAL1",
			"airline": {
				"iata": "DL",
				"icao": "DAL"
			}
        }
    ]
}
```

The data may contain other fields but the above structure and field naming is assumed by the model builder.

The JSON files are read, the relevant data is extracted and then the results are written to a CSV file:

```csv
number,callSign,airline_iata,airline_icao
HF700,VRE700,HF,VRE
SN256,BEL256,SN,BEL
HC309,SZN309,HC,SZN
AF702,AFR702,AF,AFR
```

The model builder reads the CSV file and generates a set of CSV files, one for each layer in the ruleset. These are then imported into the database using the lookup tool.

## Layer 1 - Confirmed Mappings

If there is a confirmed mapping between a callsign and an IATA flight number, that mapping is saved as-is. The nature of the training data is such that all flights in it will be stored as confirmed mappings but additional layer 2, 3 and 4 rules will be populated based on that data for cases where a flight isn't held as a confirmed mapping.

## Layer 2 - Number/Suffix Rules

Suppose the model is being trained on the following data set:

| Callsign | Numeric Part | Suffix | Digits |
| -------- | ------------ | ------ | ------ |
| EXS3CM   | 3            | CM     | 239    |
| EXS3CM   | 3            | CM     | 239    |
| EXS3CM   | 3            | CM     | 239    |
| EXS3CM   | 3            | CM     | 240    |
| EXS3CM   | 3            | CM     | 239    |

"Digits" are the numeric portion of the flight IATA code, for example 964 for BA964. 

For a given airline, all flights with the same numeric part and suffix are collected and the following are calculated:

| Property    | Description                                                                           |
| ----------- | ------------------------------------------------------------------------------------- |
| Support     | The number of times the numeric part/suffix combination occurs in the data set        |
| Occurrences | The number of times the numeric part/suffix/digits combination occurs in the data set |
| Purity      | Occurrences / Suport for a given numeric part/suffix/digits combination               |

For the example data set, this yields:

| Callsign | Numeric Part | Suffix | Digits | Support | Ocurrences | Purity |
| -------- | ------------ | ------ | ------ | ------- | ---------- | ------ |
| EXS3CM   | 3            | CM     | 239    | 5       | 4          | 0.8    |
| EXS3CM   | 3            | CM     | 240    | 5       | 1          | 0.2    |

The training script imposes (configurable) minimum values for support and purity to determine whether a rule is retained or discarded. The rationale is that "Support" represents how much data is available in the training set to support the rule and "Purity" represents how consistent a pattern is in the data set. If either are too low, the rule is discarded.

## Layer 3 - Suffix Delta Rules

In airline operations, a rotation is the sequence of flights a single aircraft performs during a duty period or day — effectively that aircraft’s itinerary for the day. For example:

| Leg | From     | To       | Callsign (ICAO) | Suffix | Flight number (IATA) |
| --- | -------- | -------- | --------------- | ------ | -------------------- |
| 1   | Leeds    | Alicante | EXS3CM          | CM     | LS239                |
| 2   | Alicante | Leeds    | EXS4CM          | CM     | LS240                |
| 3   | Leeds    | Tenerife | EXS5CM          | CM     | LS243                |
| 4   | Tenerife | Leeds    | EXS6CM          | CM     | LS244                |

Note that this is a made-up example, not necessarily and exmple of a real rotation. In this example, all four flights are operated by the same aircraft and crew during one rotation and the airline uses the same suffixto tag all legs of that aircraft’s day.

Some airlines use letter suffixes in their ICAO callsigns (e.g. EXS3CM) that encode an offset or rotation index from the flight’s published IATA number.

So while the numeric part of the callsign (3 or 24) doesn’t match the published flight digits (239), it *moves toward* it by a consistent numeric difference that is termed a "delta" in this model.

```
Delta = IATA-Digits - Callsign-Numeric-Part
```

And working from the Delta and Callsign:

```
IATA-Digits = Delta + Callsign-Numeric-Part
```

For example, for Jet2 (EXS/LS), for example, many “CM”-suffixed flights follow roughly:

| Airline | Callsign | Numeric Part | Delta | IATA Flight Number |
| ------- | -------- | ------------ | ----- | ------------------ |
| Jet2    | EXS3CM   | 3            | 236   | LS239              |

Suppose the model is being trained on the following data set: 

| Callsign | Numeric Part | Suffix | Digits |
| -------- | ------------ | ------ | ------ |
| EXS3CM   | 3            | CM     | 239    |
| EXS4CM   | 4            | CM     | 240    |
| EXS5CM   | 5            | CM     | 241    |
| EXS6CM   | 6            | CM     | 242    |

For each airline, all callsigns with the same trailing digits are collected and the delta is calculated:

| Callsign | Numeric Part | Suffix | Digits | Delta |
| -------- | ------------ | ------ | ------ | ----- |
| EXS3CM   | 3            | CM     | 239    | 236   |
| EXS4CM   | 4            | CM     | 240    | 236   |
| EXS5CM   | 5            | CM     | 241    | 236   |
| EXS6CM   | 6            | CM     | 242    | 236   |

For each suffix/delta combination, the following are calculated:

| Property    | Description                                                                           |
| ----------- | ------------------------------------------------------------------------------------- |
| Support     | The number of times the numeric part/suffix combination occurs in the data set        |
| Occurrences | The number of times the numeric part/suffix/digits combination occurs in the data set |
| Purity      | Occurrences / Suport for a given numeric part/suffix/digits combination               |

For the example data set, this yields:

| Suffix | Delta | Support | Ocurrences | Purity |
| ------ | ----- | ------- | ---------- | ------ |
| CM     | 236   | 4       | 4          | 1.0    |

The training script imposes (configurable) minimum values for support and purity to determine whether a rule is retained or discarded. The rationale is that "Support" represents how much data is available in the training set to support the rule and "Purity" represents how consistent a pattern is in the data set. If either are too low, the rule is discarded.

## Layer 4 - Constant Offset/Prefix and Identity Mapping

This layer captures cases where most flights from a given airline follow a single, consistent pattern between the numeric part of the callsign and the digits in the IATA flight number. The pattern may either be *constant offset*, *constant prefix* or *identity mapped*.

### Constant Offset

The IATA digits are always the numeric part of the callsign plus or minus a fixed number or, *delta*, as discussed under layer 3, above.

```
IATA-Digits = Delta + Callsign-Numeric-Part
```

Examples might be:

| Callsign | IATA Flight Code | Delta |
| -------- | ---------------- | ----- |
| ABC12    | XY237            | 225   |
| ABC13    | XY238            | 225   |
| ABC14    | XY239            | 225   |

For each flight for an airline, the delta is calculated and the support, majority value and purity are calculated, per the previous section. Threshold values are applied to determine whether the delta is sufficiently reliable to be stored or left empty.

### Constant Prefix

The IATA digits are always the same leading digit(s) (the *prefix*) followed by the numeric part of the callsign:

```
IATA-Digits = Prefix ∘ Callsign-Numeric-Part
```

Examples might be:

| Callsign | IATA Flight Code | Prefix |
| -------- | ---------------- | ------ |
| ABC12    | XY712            | 7      |
| ABC13    | XY713            | 7      |
| ABC14    | XY714            | 7      |

For each flight for an airline, the numeric portion of the callsign and the digits from the IATA flight number are extracted. If all entries end in the numeric portion from the callsign with the same prefix, that prefix is stored.

### Identity Mapped

For a given airline, the training script calculates how often the IATA digits are the same as the numeric part of the callsign. Threshold values are applied to determine whether result is sufficiently reliable to flag the airline as "identity mapped" or not.

### Runtime Use

| Condition                     | IATA Flight Code Digits           |
| ----------------------------- | --------------------------------- |
| Constant Prefix is Set        | prefix ∘ numeric-part-of-callsign |
| Constant Delta is Set         | delta + numeric-part-of-callsign  |
| Identity Rate Meets Threshold | numeric-part-of-callsign          |
