**Otterbrix**: Columnar storage (Datafraem)  is entirely based on Arrow data types and backed by Arrow memory arrays. This makes data processing cache-efficient and well-supported for Inter Process Communication. Most data types follow the exact implementation from Arrow, with exception of Utf8 (this is actually LargeUtf8), Categorical, and Object (support is limited). The data types are:


| SQL         | Otterbrix                                    | DataFrame | Description |
|--------------------|----------------------------------------|--------------------------|-------------|
| SMALLINT           | short (signed/unsigned)  int16_t               | Int16                    | Small integer |
| INTEGER            | int32_t                                    | Int32                    | Integer |
| BIGINT             | int64_t                              | Int64                    | Big integer |
| DECIMAL, NUMERIC   | decimal                  | Decimal                  | Decimal number |
| REAL               | float                                  | Float                    | Floating point number |
| DOUBLE PRECISION   | double                                 | Double                   | Double precision floating point number |
| CHAR(N), CHARACTER(N) | std::string                          | String, LargeString      | Character or string |
| VARCHAR(N), CHARACTER VARYING(N) | std::string                | String, LargeString      | Variable length string |
| TEXT               | std::string                            | String, LargeString      | Large text |
| BOOLEAN            | bool                                   | Boolean                  | Boolean value |
| DATE               | chrono(uint64_t)                   | Date32, Date64           | Date |
| TIME               | chrono(uint64_t)                   | Time32, Time64           | Time |
| TIMESTAMP          | chrono(uint64_t)                   | Timestamp                | Date and time |
| ARRAY              | std::array, std::vector                | List, LargeList          | Arrays |
| JSON, JSONB        | document                   | no direct equivalent     | JSON data structures |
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


To learn more about the internal representation of these data types, check the [Arrow columnar format](https://arrow.apache.org/docs/format/Columnar.html).