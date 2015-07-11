Sonar Functional Test Harness
===

---

This wiki covers usage examples of the library.

Simple Example
--------------

```groovy
class FunctionalSpec extends FunctionalSpecBase {

    def "we can run sonar-runner"(){
        when:
        runSonarRunner()

        then:
        analysisFinishedSuccessfully()
        analysisLogDoesNotContainErrorsOrWarnings()
    }
}
```

Checking Builds Break
---------------------
```groovy
class FunctionalSpec extends FunctionalSpecBase {
    def "we can break an analysis"(){
	when: 'i add garbage to the sonar project properties file and run an analysis'
	sonarProjectFile << 'sonar.language=KDHFkjadfkjsdf'
	runSonarRunner()

	then:
	analysisFailed()
	analysisLogContains("ERROR: Caused by: You must install a plugin that supports the language 'KDHFkjadfkjsdf'")
    }
}
```

Query Project/File Metrics
--------------------------
```groovy
class FunctionalSpec extends FunctionalSpecBase {
    def "we can query projects metrics as part of a test"(){
	given:
	runSonarRunner()

	expect:
	theFollowingProjectMetricsHaveTheFollowingValue([violations:0, sqale_index:0])
    }

    def "we can query a files metrics during a test"(){
	given:
	file('HelloWorld.java') << """public class HelloWorld {

                                        public static void main(String[] args) {
                                            System.out.println("Hello, World");
                                        }

                                    }"""

	when:
	runSonarRunner()

	then:
	theFollowingFileMetricsHaveTheFollowingValue("HelloWorld.java", [ncloc:5, lines:7])
    }
}
```