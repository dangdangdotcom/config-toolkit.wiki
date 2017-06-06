### application.yml
```
config-toolkit:
  connect-str: 192.168.5.99:2181
  root-node: /projectx/modulex
  version: 1.0.0
```

### 添加config bean
```
@Configuration
public class ConfigToolkitConfig {

    @Bean
    public ZookeeperConfigProfile getConfigProfile(@Value("${config-toolkit.connect-str}") String connectStr,
                                                   @Value("${config-toolkit.root-node}") String rootNode,
                                                   @Value("${config-toolkit.version}") String version) {
        return new ZookeeperConfigProfile(connectStr, rootNode, version);
    }

    @Bean
    public ConfigGroup getConfigGroup(ZookeeperConfigProfile configProfile) {
        return new ZookeeperConfigGroup(configProfile, "property-group1");
    }

}
```

### 确保config bean在spring boot的扫描路径中

### demo地址
[https://github.com/crnlmchina/config-toolkit-with-spring-boot](https://github.com/crnlmchina/config-toolkit-with-spring-boot)