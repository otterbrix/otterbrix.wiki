| PostgreSQL         | C++                                    | Apache Arrow (DataFrame) | Description |
|--------------------|----------------------------------------|--------------------------|-------------|
| SMALLINT           | short (signed/unsigned)                | Int16                    | Small integer |
| INTEGER            | int                                    | Int32                    | Integer |
| BIGINT             | long long                              | Int64                    | Big integer |
| DECIMAL, NUMERIC   | no direct equivalent                   | Decimal                  | Decimal number |
| REAL               | float                                  | Float                    | Floating point number |
| DOUBLE PRECISION   | double                                 | Double                   | Double precision floating point number |
| CHAR(N), CHARACTER(N) | char, char[N]                          | String, LargeString      | Character or string |
| VARCHAR(N), CHARACTER VARYING(N) | std::string                | String, LargeString      | Variable length string |
| TEXT               | std::string                            | String, LargeString      | Large text |
| BOOLEAN            | bool                                   | Boolean                  | Boolean value |
| DATE               | no direct equivalent                   | Date32, Date64           | Date |
| TIME               | no direct equivalent                   | Time32, Time64           | Time |
| TIMESTAMP          | no direct equivalent                   | Timestamp                | Date and time |
| ARRAY              | std::array, std::vector                | List, LargeList          | Arrays |
| JSON, JSONB        | no direct equivalent                   | no direct equivalent     | JSON data structures |
| UUID               | no direct equivalent                   | no direct equivalent     | Universal Unique Identifier |
| BIT(N)             | std::bitset<N>                         | no direct equivalent     | Bit string |
| BYTEA              | std::vector<unsigned char>             | Binary, LargeBinary      | Binary data |
| -                  | -                                      | UInt8, UInt16, UInt32, UInt64 | Unsigned integers of various bit widths |
| -                  | -                                      | HalfFloat                | Half precision floating point number |
| -                  | -                                      | FixedSizeBinary          | Fixed size binary data |
| -                  | -                                      | FixedSizeList            | Fixed size lists |
| -                  | -                                      | Map                      | Key-value pair data structure |
| -                  | -                                      | Struct                   | Structure containing a set of fields with various data types |
| -                  | -                                      | Union                    | Data type that can hold values of different types |
| -                  | -                                      | Dictionary               | Dictionary for efficient encoding of repeating values |
| -                  | -                                      | Null                     | Special data type for representing NULL values |
