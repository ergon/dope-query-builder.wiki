# Setup Guide for DOPE Query Builder 
## Introduction
This guide outlines how to integrate the DOPE Query Builder into your Kotlin projects using either Gradle Kotlin DSL (_build.gradle.kts_) or Groovy DSL (_build.gradle_).

## Prerequisites
Before you start, make sure you have the following ready:

* A Kotlin project setup within an IDE that supports Gradle (like IntelliJ IDEA).
* Basic knowledge of Gradle and your chosen DSL (Kotlin or Groovy).

## Adding DOPE to Your Project
### Step 1: Configure the JitPack Repository
DOPE Query Builder is distributed through JitPack, which means you need to add JitPack as a repository to your project. This ensures that Gradle can fetch DOPE from the specified location.

**For Gradle Kotlin DSL (build.gradle.kts):**
```kotlin
repositories {
    mavenCentral()
    maven(url = "https://jitpack.io")
}
```

<details>
<summary><b>For Gradle Groovy DSL (build.gradle):</b></summary>

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```

</details>

### Step 2: Add the Dependency
Include DOPE Query Builder as a dependency in your project. Make sure to replace `<Version>` with the newest JitpackVersion of DOPE:

[![](https://jitpack.io/v/ergon/dope-query-builder.svg)](https://jitpack.io/#ergon/dope-query-builder)

**For Gradle Kotlin DSL (build.gradle.kts):**
```kotlin
dependencies {
    implementation("com.github.ergon.dope-query-builder:core:<Version>")
    implementation("com.github.ergon.dope-query-builder:crystal-map-connector:<Version>")
}
```

<details>
<summary><b>For Gradle Groovy DSL (build.gradle):</b></summary>

```groovy
dependencies {
    implementation 'com.github.ergon.dope-query-builder:core:<Version>'
    implementation 'com.github.ergon.dope-query-builder:crystal-map-connector:<Version>'
}
```

</details>

### Step 3: Sync Your Project
After updating your build.gradle.kts file, sync your project with Gradle to ensure all dependencies are properly downloaded. This can typically be done through your IDE or by running the following command in your terminal:

```bash
./gradlew --refresh-dependencies
```