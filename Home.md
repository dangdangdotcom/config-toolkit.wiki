# 分布配置工具包

#### 在大型集群和分布式应用中，配置也是应该考虑需要复用的重要因素，如果配置分布在集群结点中，修改同步就比较麻烦，而且比较容易出错。

#### 特性
* 集中管理集群配置
* 实现配置热更新
* Spring集成
* 配置管理web界面

#### 使用
1. 直接使用
<pre><code>
      ConfigFactory configFactory = new ConfigFactory(connectStr, rootNode);
      ConfigNode node = configFactory.getConfigNode("group0");
      Assert.assertNotNull(node.getProperty("name"));
</code></pre>