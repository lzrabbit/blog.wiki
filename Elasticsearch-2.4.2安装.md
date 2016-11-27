# elasticsearch 2.4.2安装

1. 安装jdk1.7或jdk1.8
2. 下载安装包 

        wget -c https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.2/elasticsearch-2.4.2.tar.gz
        
3. 解压 tar zxf elasticsearch-2.4.2.tar.gz
4. 修改配置文件  vi elasticsearch-2.4.2/config/elasticsearch.yml

        cluster.name: 自定义你的集群名称
        node.name: 自定义你的节点名称
        network.host: 服务器IP(这里一定要设置,否则访问不了)
        http.port: 9200
        
    
5. 设置内存方式1 修改配置文件 vi elasticsearch-2.4.2/bin/elasticsearch.in.sh

    `ES_MIN_MEM=2g  
    `ES_MAX_MEM=2g
6. 设置内存方式2 定义环境变量 vi ~/.bash_profile

        export ES_HEAP_SIZE=2g
    
7. 安装head插件（别问我为什么装这个东西，查到的资料以及同事都用的这个）

        elasticsearch-2.4.2/bin/plugin install mobz/elasticsearch-head
        
8. 以守护进程方式启动 

        elasticsearch-2.4.2/bin/elasticsearch -d
        
9. 启动完成后，访问http://你的host:9200/_plugin/head/

# kibana 4.6.3安装

1. 下载安装文件

        wget -c https://download.elastic.co/kibana/kibana/kibana-4.6.3-linux-x86_64.tar.gz
        
2. 解压文件

        tar zxf kibana-4.6.3-linux-x86_64.tar.gz
        
3. 修改配置文件

        vi kibana-4.6.3-linux-x86_64/config/kibana.yml
        
        server.port: 5601
        server.host: "服务器IP"
        elasticsearch.url: "http://es的host:es端口号"
        
4. 安装sens插件（可选）

        kibana-4.6.3-linux-x86_64/plugin -install elastic/sense
        
5. 启动kibana

        nohup kibana/bin/kibana &
        
6. 