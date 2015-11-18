1. git clone https://github.com/dangdangdotcom/config-toolkit.git
2. cd zk-sync
3. mvn clean package
4. unzip zk-sync-bin.zip

##### [例1] 同步数据不覆盖，遇到已存在节点跳过
`java -jar zk-sync.jar zk1-host:2181 k2-host:2181 /aaa/bbb`
##### [例2] 同步数据并覆盖已存在节点
`java -jar zk-sync.jar zk1-host:2181 k2-host:2181 /aaa/bbb 1`