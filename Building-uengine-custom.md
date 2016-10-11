## Partial build

```
cd /java/essencia-custom/
mvn clean install -Dmaven.test.skip=true

```

## Full build

```

cd /Users/kimsh/metaworks-github/metaworks3/
mvn clean install -Dmaven.test.skip=true

cd /java/process-codi-github2/
mvn clean install -Dmaven.test.skip=true

cd /java/uengine-bpm-github/
mvn clean install -Dmaven.test.skip=true

cd /java/essencia-github/
mvn clean install -Dmaven.test.skip=true

cd /java/essencia-custom/
mvn clean install -Dmaven.test.skip=true


```
* Each directory path must be replaced with your settings.

## Offline build
offline build is faster than on-line build. add -o option.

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

# Note

1. proess-codi 프로젝트와 uengine-bpm 프로젝트 간에는 상호참조가 벌어지는 경우가 있기 때문에 process-codi를 빌드하면서 빌드오류가 나는 경우는 uengine-bpm 을 먼저 빌드한 후, process-codi 를 다시 빌드하면 해결됩니다.