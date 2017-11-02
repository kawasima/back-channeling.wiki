
# Run & Build for production 

How to execute by leiningen.

```shell
BC_CONFIG_PATH=xxx.edn lein run
```

How to build.

```shell
BC_CONFIG_PATH=xxx.edn lein jar
lein pom
mvn assembly:single
```