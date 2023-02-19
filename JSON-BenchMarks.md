# JParse is fast

<img width="1196" alt="image" src="https://user-images.githubusercontent.com/382678/219976407-eb8200f1-d038-44e2-bea7-504181fc2f52.png">
<img width="1164" alt="image" src="https://user-images.githubusercontent.com/382678/219976440-10ca4901-4a81-4d44-87e4-0fc970955fd4.png">

<img width="875" alt="image" src="https://user-images.githubusercontent.com/382678/219976362-2c2e88c7-dc26-4ceb-b9d6-ba664c1ca246.png">

<img width="1196" alt="image" src="https://user-images.githubusercontent.com/382678/219976427-4aa88b85-69e3-49a2-9301-4d28f4ea4d8f.png">


<img width="1138" alt="image" src="https://user-images.githubusercontent.com/382678/219976452-6015cf98-36ab-4f42-a070-9dcada610cec.png">

Although JParse might be fast. Jackson, for example, is well-known and has 15 to 20 years of maturity (bug fixes). 
Unless you are looking for a small JSON parser, you are always better off using Jackson. 
JParse is excellent for folks who want to either embed a parser (copy and paste JParse into their project giving credit to JParse, of course) or want a lightweight JSON parser that works well for things like AWS Lambda or a Docker image. If you want powerful JSON parsing with a small footprint, JParse is your pick. 

#### Parsing normal JSON

```text
Benchmark                                  Mode  Cnt       Score   Error  Units
BenchMark.simpleDeserializeJParseWebXML    thrpt    2  237334.575          ops/s
BenchMark.simpleDeserializeJacksonWebXML   thrpt    2  114135.958          ops/s
```

```text 
Benchmark                            Mode  Cnt        Score   Error  Units
BenchMark.simpleDeserializeJParseGlossary    thrpt    2  1059241.326          ops/s
BenchMark.simpleDeserializeJacksonGlossary   thrpt    2   466824.567          ops/s
```

```text 

Benchmark                                      Mode  Cnt        Score   Error  Units
BenchMark.readGlossaryJParse                  thrpt    2  1034323.573          ops/s
BenchMark.readGlossaryNoggit                  thrpt    2   830511.356          ops/s
BenchMark.readGlossaryNoggitObjectBuilder     thrpt    2   541948.355          ops/s
BenchMark.readGlossaryJackson                 thrpt    2   468925.690          ops/s

```

```text
BenchMark.readWebJSONJParse                   thrpt    2   220019.324          ops/s
BenchMark.readWebJSONJackson                  thrpt    2   104249.861          ops/s
```

#### Parsing large primitive arrays and basic values

```text 

Benchmark                             Mode  Cnt        Score   Error  Units
BenchMark.jParseBigDecimalArrayFast  thrpt    2  1201663.430          ops/s
BenchMark.jacksonBigDecimalArray     thrpt    2   722409.093          ops/s


BenchMark.jParseDoubleArrayFast      thrpt    2   890538.018          ops/s
BenchMark.jacksonDoubleArray         thrpt    2   627404.869          ops/s


BenchMark.jParseFloatArrayFast       thrpt    2   894741.821          ops/s
BenchMark.jacksonFloatArray          thrpt    2   484765.612          ops/s



Benchmark                       Mode  Cnt        Score   Error  Units
BenchMark.jParseBigIntArray    thrpt    2   889298.905          ops/s
BenchMark.jacksonBigIntArray   thrpt    2   888873.432          ops/s

BenchMark.jParseIntArray       thrpt    2  1541039.040          ops/s
BenchMark.jacksonIntArray      thrpt    2  1124429.948          ops/s

BenchMark.jParseLongArray      thrpt    2  1418787.047          ops/s
BenchMark.jacksonLongArray     thrpt    2  1163603.399          ops/s
```

#### Serialize and Deserialize 
```text 

Benchmark                                         Mode  Cnt       Score   Error  Units
BenchMark.deserializeIntoMapJParseAndSerialize   thrpt    2  867284.089          ops/s
BenchMark.deserializeIntoMapJacksonAndSerialize  thrpt    2  264564.015          ops/s

```

```text
Benchmark                                                    Mode  Cnt       Score   Error  Units
BenchMark.deserializeIntoMapJParseAndGetPathThenSerialize   thrpt    2  788400.189          ops/s
BenchMark.deserializeIntoMapJacksonAndGetPathThenSerialize  thrpt    2  285313.787          ops/s
```


#### Working with Paths

```text

Benchmark                                        Mode  Cnt       Score   Error  Units
BenchMark.simpleDeserializeJParseThenPathGrab   thrpt    2  445645.130          ops/s
BenchMark.simpleDeserializeJacksonThenPathGrab  thrpt    2  293524.053          ops/s



Benchmark                                       Mode  Cnt       Score   Error  Units
BenchMark.simpleDeserializeJParseThenPathGrab  thrpt    2  467119.563          ops/s
BenchMark.simpleDeserializeJaywayThenPathGrab  thrpt    2  382242.810          ops/s


Benchmark                                             Mode  Cnt       Score   Error  Units
BenchMark.simpleDeserializeJParseThenPathGrabWEBXML  thrpt    2  142538.504          ops/s
BenchMark.simpleDeserializeJaywayThenPathGrabWEBXML  thrpt    2  113641.983          ops/s



```