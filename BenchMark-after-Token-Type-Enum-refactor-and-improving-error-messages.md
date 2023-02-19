```
Benchmark                         Mode  Cnt       Score   Error  Units
BenchMark.readWebJSONJParse      thrpt    2  214720.377          ops/s
BenchMark.readWebJSONNoggitStax  thrpt    2  211375.573          ops/s


Benchmark                                      Mode  Cnt        Score   Error  Units
BenchMark.readGlossaryJParse                  thrpt    2  1034323.573          ops/s
BenchMark.readGlossaryJackson                 thrpt    2   468925.690          ops/s
BenchMark.readGlossaryNoggit                  thrpt    2   830511.356          ops/s
BenchMark.readWebGlossaryNoggitObjectBuilder  thrpt    2   541948.355          ops/s

Benchmark                          Mode  Cnt        Score   Error  Units
BenchMark.jParseBigDecimalArray   thrpt    2  1169605.828          ops/s
BenchMark.jParseDoubleArray       thrpt    2   792797.138          ops/s
BenchMark.jParseDoubleArrayFast   thrpt    2   941945.264          ops/s
BenchMark.jacksonBigDecimalArray  thrpt    2   702073.384          ops/s
BenchMark.jacksonDoubleArray      thrpt    2   631449.040          ops/s

Benchmark                        Mode  Cnt       Score   Error  Units
BenchMark.jParseFloatArray      thrpt    2  696615.529          ops/s
BenchMark.jParseFloatArrayFast  thrpt    2  907420.628          ops/s
BenchMark.jacksonFloatArray     thrpt    2  482510.441          ops/s

Benchmark                        Mode  Cnt       Score   Error  Units
BenchMark.jParseFloatArray      thrpt    2  778255.921          ops/s
BenchMark.jParseFloatArrayFast  thrpt    2  875096.548          ops/s
BenchMark.jacksonFloatArray     thrpt    2  465653.001          ops/s


Benchmark                       Mode  Cnt        Score   Error  Units
BenchMark.jParseBigIntArray    thrpt    2   934664.426          ops/s
BenchMark.jacksonBigIntArray   thrpt    2   932493.159          ops/s

BenchMark.jParseIntArray       thrpt    2  1625546.706          ops/s
BenchMark.jacksonIntArray      thrpt    2  1187126.168          ops/s

BenchMark.jParseLongArray      thrpt    2  1588664.028          ops/s
BenchMark.jacksonLongArray     thrpt    2  1142003.413          ops/s


Benchmark                                                    Mode  Cnt       Score   Error  Units
BenchMark.deserializeIntoMapJParseAndGetPathThenSerialize   thrpt    2  737778.017          ops/s
BenchMark.deserializeIntoMapJacksonAndGetPathThenSerialize  thrpt    2  278654.871          ops/s

BenchMark.jparsePathGrabWebXML                              thrpt    2  143232.868          ops/s
BenchMark.jaywayPathGrabWebXML                              thrpt    2  110607.658          ops/s

BenchMark.jparsePathGrabGlossary                            thrpt    2  423813.900          ops/s
BenchMark.jaywayThenPathGrabGlossary                        thrpt    2  362598.671          ops/s
BenchMark.jacksonPathGrabGlossary                           thrpt    2  281671.761          ops/s
```