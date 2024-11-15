Welcome to the Slate wiki!

# Usage

Public builds of Slate can be found on the [Modrinth](https://modrinth.com/mod/slates) page.

To use Slate as a dependency you can find the artefact on our [public Maven repository](https://maven.andante.dev/#/releases/net/mcbrawls/slate).

`build.gradle`
```gradle
repositories {
    maven {
        name = "Andante's Maven"
        url  = "https://maven.andante.dev/releases/"
    }
}

dependencies {
    include modImplementation ("net.mcbrawls:slate:$slate_version")
}
```

`gradle.properties`
```properties
slate_version=1.0
```

# Getting Started

To get started, [go and create your first slate!](https://github.com/mcbrawls/slate/wiki/Creating-Your-First-Slate)
