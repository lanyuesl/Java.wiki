```java
import java.io.PrintWriter;
import java.io.StringWriter;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
public class Test {
    private static Logger logger = LoggerFactory.getLogger(Test.class);
    public void run() {
        try {
            doSomething();
        }
        catch (Exception e) {
            StringWriter stringWriter = new StringWriter();
            e.printStackTrace(new PrintWriter(stringWriter));
            logger.error(stringWriter.toString());
        }
    }
}
```
