# Crystal-Map-Connector Module

The Crystal-Map-Connector module integrates types of the [crystal-map framework](https://github.com/SchwarzIT/crystal-map) (_CMTypes_) into the DOPE framework. _CMTypes_ represent specialized data types that can be used similarly to the types in the Core Module.

With this connector, any function that operates on Core Module types can also be applied to CMTypes, providing a consistent and extended functionality.

## Using CMTypes

There are two approaches to use the _CMTypes_ in DOPE: creating them manually or using them through Schemas.

### Using CMTypes Manually

You can create different _CMTypes_ (_CMField, CMList, CMObject, CMObjectList_) by including the crystal-map-api framework:

**For Gradle Kotlin DSL (build.gradle.kts):**

```kotlin
dependencies {
    implementation("com.github.SchwarzIT.crystal-map:crystal-map-api:3.18.0")
}
```

<details>
<summary><b>For Gradle Groovy DSL (build.gradle):</b></summary>

```groovy
dependencies {
    implementation 'com.github.SchwarzIT.crystal-map:crystal-map-api:3.18.0'
}
```

</details>

The objects can then be created like this:

```kotlin
import com.schwarz.crystalapi.schema.CMField
import com.schwarz.crystalapi.schema.CMList

val cmPersonAge = CMField<Number>("age", "person")
val cmPersonHobbies = CMList<String>("hobbies", "person")
```

### Using CMTypes Through Schemas

Crystal-map also provides a possibility to create [schemas](https://github.com/SchwarzIT/crystal-map/wiki/%5B2%5D-Entity---MapWrapper#schemas), which then contain your defined fields.

## Clauses

The _CMTypes_ can be used exactly the same as the fields in the Core Module.

```kotlin
val result = QueryBuilder()
    .select(cmPersonAge, cmPersonHobbies) // These CMTypes were created above
    .build()

// result.queryString = "SELECT person.age, person.hobbies"
```

### Example

Combining multiple Clauses using _CMTypes_ can be done in a similar manner as with the Core Module:

```kotlin
val personBucket = UnaliasedBucket("person")

val result = QueryBuilder()
    .select(personBucket.asterisk())
    .from(personBucket)
    .where(cmPersonAge.isGreaterThan(18).and(
        "Football".inArray(cmPersonHobbies)
    ))
    .groupBy(cmPersonAge)
    .limit(10)
    .offset(5)
    .build()

// result.queryString = "SELECT person.* FROM person WHERE (person.age > 18 AND 'Football' IN person.hobbies) GROUP BY person.age LIMIT 10 OFFSET 5"
```
