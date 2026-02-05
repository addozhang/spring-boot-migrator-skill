# Custom Parent POM Migration Strategy

## Problem

Projects using custom parent POMs face challenges:
- Parent manages Spring Boot version
- Parent also manages internal company libraries
- Direct Spring Boot 3 upgrade requires parent update

## Two Strategies

### Strategy 1: Update Parent POM First

**When to use**: You control the parent POM and can update it.

**Steps**:
1. Create a new parent POM version supporting Spring Boot 3
2. Update internal libraries for Jakarta compatibility
3. Release new parent version
4. Update projects to use new parent

**Pros**: Centralized version management maintained
**Cons**: Requires coordinating parent POM and library updates first

---

### Strategy 2: BOM Import Pattern ⭐ Recommended

**When to use**: Parent POM update is complex or you want faster iteration.

**Steps**:

1. **Remove parent POM**:
```xml
<!-- Remove this -->
<!-- <parent>
    <groupId>com.company</groupId>
    <artifactId>company-parent</artifactId>
    <version>1.0.0</version>
</parent> -->
```

2. **Import BOMs via dependencyManagement**:
```xml
<dependencyManagement>
    <dependencies>
        <!-- Spring Boot BOM -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.10</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        
        <!-- Company internal BOM (if exists) -->
        <dependency>
            <groupId>com.company</groupId>
            <artifactId>company-dependencies-bom</artifactId>
            <version>2.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

3. **Add Spring Boot Maven Plugin** (was provided by parent):
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

4. **Restore other parent-provided configurations**:

Check what the parent POM was providing:
```bash
# View effective POM with parent
mvn help:effective-pom > effective-with-parent.xml

# After removing parent
mvn help:effective-pom > effective-without-parent.xml

# Compare
diff effective-with-parent.xml effective-without-parent.xml
```

Common items to restore:
- Java version: `<properties><java.version>21</java.version></properties>`
- Maven compiler plugin configuration
- Source encoding: `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`

**Pros**: 
- Faster migration (no parent update needed)
- Decouples Spring Boot version from company libs
- More flexibility per-project

**Cons**: 
- Loses centralized configuration
- Slightly more verbose POM

---

## Company Internal Libraries

### If Libraries Use javax.*

**Option A**: Update libraries to Jakarta first
```xml
<dependency>
    <groupId>com.company</groupId>
    <artifactId>company-lib</artifactId>
    <version>2.0.0</version> <!-- New Jakarta version -->
</dependency>
```

**Option B**: Use Jakarta Migration Tool to transform JARs

Download tool:
```bash
wget https://repo1.maven.org/maven2/org/apache/tomcat/jakartaee-migration/1.0.7/jakartaee-migration-1.0.7-shaded.jar
```

Transform dependency JARs:
```bash
java -jar jakartaee-migration-1.0.7-shaded.jar \
  ~/.m2/repository/com/company/company-lib/1.0.0/company-lib-1.0.0.jar \
  /tmp/company-lib-1.0.0-jakarta.jar
```

Install transformed JAR locally:
```bash
mvn install:install-file \
  -Dfile=/tmp/company-lib-1.0.0-jakarta.jar \
  -DgroupId=com.company \
  -DartifactId=company-lib \
  -Dversion=1.0.0-jakarta \
  -Dpackaging=jar
```

Use in POM:
```xml
<dependency>
    <groupId>com.company</groupId>
    <artifactId>company-lib</artifactId>
    <version>1.0.0-jakarta</version>
</dependency>
```

---

## Recommended Workflow

For custom parent POM projects, follow this sequence:

1. **Assess**: Check if parent can be updated quickly
2. **Choose strategy**: 
   - Fast path → Strategy 2 (BOM import)
   - Coordinated → Strategy 1 (Update parent first)
3. **Handle libraries**: Update or transform internal deps
4. **Migrate**: Run OpenRewrite as normal
5. **Validate**: Extra testing for internal lib integration

## Example: Full BOM Conversion

**Before** (custom parent):
```xml
<parent>
    <groupId>com.company</groupId>
    <artifactId>company-spring-boot-parent</artifactId>
    <version>2.7.0</version>
</parent>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>com.company</groupId>
        <artifactId>company-auth-lib</artifactId>
    </dependency>
</dependencies>
```

**After** (BOM import):
```xml
<properties>
    <java.version>21</java.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.10</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.company</groupId>
            <artifactId>company-bom</artifactId>
            <version>2.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>com.company</groupId>
        <artifactId>company-auth-lib</artifactId>
        <version>2.0.0</version> <!-- Jakarta version -->
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```
