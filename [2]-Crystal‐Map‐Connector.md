# Crystal-Map-Connector Module

The Crystal-Map-Connector module integrates types of the [crystal-map framework](https://github.com/SchwarzIT/crystal-map) (_CMTypes_) into the DOPE framework. _CMTypes_ are specialized data types that can be used the same way as the types in the Core Module.

With this connector, any function that operates on Core Module types can also be applied to `CMTypes`, giving you consistent and extended functionality across both.

## Using CMTypes

There are two approaches to using `CMTypes` in DOPE: creating them manually, or letting a schema generate them for you.

### Using CMTypes Manually

Create `CMTypes` (`CMJsonField`, `CMJsonList`, `CMObjectField`, `CMObjectList`, `CMConverterField`, `CMConverterList`) by adding the crystal-map-api dependency:

**For Gradle Kotlin DSL (build.gradle.kts):**

```kotlin
dependencies {
    implementation("com.github.SchwarzIT.crystal-map:crystal-map-api:4.1.0")
}
```

<details>
<summary><b>For Gradle Groovy DSL (build.gradle):</b></summary>

```groovy
dependencies {
    implementation 'com.github.SchwarzIT.crystal-map:crystal-map-api:4.1.0'
}
```

</details>

Instances can then be created like this:

```kotlin
import com.schwarz.crystalapi.schema.CMJsonField
import com.schwarz.crystalapi.schema.CMJsonList
import com.schwarz.crystalapi.schema.CMConverterField

val cmPersonAge = CMJsonField<Number>("age", "person")
val cmPersonHobbies = CMJsonList<String>("hobbies", "person")
val cmPersonBirthday = CMConverterField<java.util.Date, String>(
    "birthday",
    "person",
    DateStringConverterInstance,
) // see crystal-map for converters
```

### Using CMTypes Through Schemas

Crystal-map also provides a way to create [schemas](https://github.com/SchwarzIT/crystal-map/wiki/%5B2%5D-Entity---MapWrapper#schemas) which hold your defined fields:

```kotlin
public open class ReturnSchema(
    path: String = "",
) : Schema {
    public val DEFAULT_TYPE: String = "Return"

    public val type: CMJsonField<String> = CMJsonField("type", path)
    public val storeId: CMJsonField<String> = CMJsonField("store_id", path)
    public val returnOrderNo: CMJsonField<String> = CMJsonField("return_order_no", path)
    public val returnReason: CMJsonField<String> = CMJsonField("return_reason", path)
    public val supplierNo: CMJsonField<String> = CMJsonField("supplier_no", path)
    public val supplierName: CMJsonField<String> = CMJsonField("supplier_name", path)
    public val returnOrderType: CMJsonField<String> = CMJsonField("returnOrderType", path)
}
```

## Clauses

`CMTypes` are used in exactly the same way as `Field`s from the Core Module. The connector wires `toDopeType()` adapters and aliasing so schema fields slot directly into any clause, expression, or function.

```kotlin
val result = QueryBuilder
    .select(cmPersonAge, cmPersonHobbies, cmPersonBirthday)
    .build(CouchbaseResolver())

// result.queryString -> "SELECT person.age, person.hobbies, person.birthday"
```

### Example

Combining multiple clauses with `CMTypes` looks just like the Core example:

```kotlin
val personBucket = UnaliasedBucket("person")

val result = QueryBuilder
    .select(personBucket.asterisk())
    .from(personBucket)
    .where(
        cmPersonAge.isGreaterThan(18)
            .and(cmPersonBirthday.isLike("__.09.____"))
            .and("Football".inArray(cmPersonHobbies)),
    )
    .groupBy(cmPersonAge)
    .limit(10)
    .offset(5)
    .build(CouchbaseResolver())

// result.queryString -> "SELECT person.* FROM person WHERE ((person.age > 18 AND person.birthday LIKE \"__.09.____\") AND \"Football\" IN person.hobbies) GROUP BY person.age LIMIT 10 OFFSET 5"
```

### Schema-based Example with Subquery

```kotlin
val syncBucket = UnaliasedBucket("sync").alias("s")
val backendBucket = UnaliasedBucket("backend").alias("b")
val storeIdParam = "asdf".asParameter("storeId")

val returnSchema = ReturnSchema()

val subquery = QueryBuilder
    .select(
        returnSchema.returnReason,
        returnSchema.returnOrderNo,
        returnSchema.returnOrderType,
    )
    .from(syncBucket)
    .where(
        returnSchema.type.isEqualTo(returnSchema.DEFAULT_TYPE)
            .and(returnSchema.storeId.isEqualTo(storeIdParam)),
    )
    .alias("s")

val bSchema = ReturnSchema(backendBucket.alias)
val sSchema = ReturnSchema("s")

QueryBuilder
    .select(
        backendBucket.asterisk(),
        sSchema.returnReason,
        sSchema.returnOrderType,
        bSchema.supplierNo.concat("-").concat(bSchema.supplierName).alias("vendor"),
    )
    .from(backendBucket)
    .join(subquery, condition = bSchema.returnOrderNo.isEqualTo(sSchema.returnOrderNo))
    .where(
        bSchema.type.isEqualTo(returnSchema.DEFAULT_TYPE)
            .and(bSchema.storeId.isEqualTo(storeIdParam)),
    )
    .build(CouchbaseResolver())
```
