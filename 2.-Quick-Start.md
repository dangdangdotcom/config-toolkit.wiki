<pre><code>
ZookeeperConfigProfile configProfile = new ZookeeperConfigProfile("zoo.host1:8181,zoo.host2:8181,zoo.host3:8181", "/projectx/modulex", "1.0.0");
GeneralConfigGroup propertyGroup1 = new ZookeeperConfigGroup(configProfile, "property-group1");

String stringProperty = propertyGroup1.get("string_property_key");
Preconditions.checkState("Config-Toolkit".equals(stringProperty));
String intProperty = propertyGroup1.get("int_property_key");
Preconditions.checkState(1123 == Integer.parseInt(intProperty));
</code></pre>