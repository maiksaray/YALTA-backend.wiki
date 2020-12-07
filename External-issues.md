# This page contains all issues that were met during initial development
Most of these issues are just bugs or missed functionality in some opensource projects

|issue | description | link |
| ---  | ---         | ---  |
| timestamp db default | Slick can return only autoinc value from insert, autoinc is not timestamp default now() | This [link](https://queirozf.com/entries/scala-slick-dealing-with-datetime-timestamp-attributes) says it should work |
| sbt stage compile non-scala | Kotlin sbt plugin compiles kotlin, but stage task provided by sbt-native-packager can't | --- |
| gradle plugin 2.8 support | gradle play plugin does not support play 2.8 only cause of tests | https://github.com/gradle/playframework/pull/154 |
| gradle play plugin bad runner | command-line params are improperly passed and require custom runner | https://github.com/gradle/playframework/issues/81 |
| AsyncSpecs not supported | scalatest+play does not provide async specs and have issues with guice | https://github.com/playframework/scalatestplus-play/issues/112 | 
| Gson hoerarchy deserialization | Gson implementation requires specific child type to deserialize hierarchical classes | https://github.com/google/gson/pull/1448 