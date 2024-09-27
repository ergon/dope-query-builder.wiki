# Crystal-Map-Connector Module

The Crystal-Map-Connector module integrates types of the [crystal-map framework](https://github.com/SchwarzIT/crystal-map) (_CMTypes_) into the DOPE framework. _CMTypes_ represent specialized data types that can be used similarly to the types in the Core Module.

With this connector, any function that operates on Core Module types can also be applied to CMTypes, providing a consistent and extended functionality.

## Using CMTypes

There are two approaches to use the _CMTypes_ in DOPE: creating them manually or using them through Schemas.

### Using CMTypes Manually

You can create different _CMTypes_ (_CMJsonField, CMJsonList, CMObjectField, CMObjectList, CMConverterField, CMConverterList_) by including the crystal-map-api framework:

**For Gradle Kotlin DSL (build.gradle.kts):**

```kotlin
dependencies {
    implementation("com.github.SchwarzIT.crystal-map:crystal-map-api:4.0.3")
}
```

<details>
<summary><b>For Gradle Groovy DSL (build.gradle):</b></summary>

```groovy
dependencies {
    implementation 'com.github.SchwarzIT.crystal-map:crystal-map-api:4.0.3'
}
```

</details>

The objects can then be created like this:

```kotlin
import com.schwarz.crystalapi.schema.CMJsonField
import com.schwarz.crystalapi.schema.CMJsonList
import com.schwarz.crystalapi.schema.CMConverterField

val cmPersonAge = CMJsonField<Number>("age", "person")
val cmPersonHobbies = CMJsonList<String>("hobbies", "person")
val cmPersonBirthday = CMConverterField<Date, String>("birthday", "person", DateStringConverterInstance) // look in crystal-map for converters
```

### Using CMTypes Through Schemas

Crystal-map also provides a possibility to create [schemas](https://github.com/SchwarzIT/crystal-map/wiki/%5B2%5D-Entity---MapWrapper#schemas), which then contain your defined fields.

## Clauses

The _CMTypes_ can be used exactly the same as the fields in the Core Module.

```kotlin
val result = QueryBuilder()
    .select(cmPersonAge, cmPersonHobbies, cmPersonBirthday) // These CMTypes were created above
    .build()

result.queryString -> SELECT person.age, person.hobbies, person.birthday
```

### Example

Combining multiple Clauses using _CMTypes_ can be done in a similar manner as with the Core Module:

```kotlin
val personBucket = UnaliasedBucket("person")

val result = QueryBuilder()
    .select(personBucket.asterisk())
    .from(personBucket)
    .where(cmPersonAge.isGreaterThan(18).and(cmPersonBirthday.isLike("__.09.____")).and("Football".inArray(cmPersonHobbies)))
    .groupBy(cmPersonAge)
    .limit(10)
    .offset(5)
    .build()

result.queryString -> SELECT person.* FROM person WHERE ((person.age > 18 AND person.birthday IS LIKE "__.09.____") AND "Football" IN person.hobbies) GROUP BY person.age LIMIT 10 OFFSET 5
```
