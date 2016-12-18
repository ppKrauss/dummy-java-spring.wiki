See [roo1/hello3pg.md](https://github.com/ppKrauss/dummy-java-spring/edit/master/roo1/hello3pg.md):

File Test1.java 

```java
package com.testroo1hello2pg;
import org.springframework.roo.addon.dbre.RooDbManaged;
import org.springframework.roo.addon.javabean.RooJavaBean;
import org.springframework.roo.addon.jpa.activerecord.RooJpaActiveRecord;
import org.springframework.roo.addon.tostring.RooToString;

@RooJavaBean
@RooToString
@RooJpaActiveRecord(identifierType = Test1PK.class, versionField = "", table = "test1", schema = "public")
@RooDbManaged(automaticallyDelete = true)
public class Test1 {
}
```

File Test1PK.java 

```java
package com.testroo1hello2pg;
import org.springframework.roo.addon.jpa.identifier.RooIdentifier;

@RooIdentifier(dbManaged = true)
public final class Test1PK {
}
```
