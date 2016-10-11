# Full build

```

cd /Users/kimsh/metaworks-github/metaworks3/
mvn clean deploy -Dmaven.test.skip=true

cd /java/process-codi-github2/
mvn clean deploy -Dmaven.test.skip=true

cd /java/uengine-bpm-github/
mvn clean deploy -Dmaven.test.skip=true

cd /java/essencia-github/
mvn clean deploy -Dmaven.test.skip=true


```
* Each directory path must be replaced with your settings.

## Offline build
offline build is faster than on-line build

```
cd /Users/kimsh/metaworks-github/metaworks3/
mvn -o clean install -Dmaven.test.skip=true

cd /java/process-codi-github2/
mvn -o clean install -Dmaven.test.skip=true

cd /java/uengine-bpm-github/
mvn -o clean install -Dmaven.test.skip=true

cd /java/essencia-github/
mvn -o clean install -Dmaven.test.skip=true

```