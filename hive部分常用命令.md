* 显示当前所在数据库：
        1. set hive.cli.print.current.db=true;
	2. set hive.cli.print.current.db=false; (不显示)

* 查看表结构：
	1. desc formatted [table_name];  
	2. desc [table_name];

* 查看表分区：
	1. show partition [table_name];

* 模糊搜索表：
	1. show tables like '*[name]*';

* 从文件加载数据进表(OVERWRITE覆盖,追加不需要OVERWRITE关键字)：
	1. LOAD DATA LOCAL INPATH '[filename.txt]' OVERWRITE into table [database.table_name];

* 查询显示列名 及 行转列显示 ：
	1. set hive.cli.print.header=true; // 打印列名
	2. set hive.cli.print.row.to.vertical=true; // 开启行转列功能, 前提必须开启打印列名功能
	3. set hive.cli.print.row.to.vertical.num=1; // 设置每行显示的列数
	
* 删除分区：
       1. alter table [table_name] drop partition(dt='2017-03-01');
       2. alter table [table_name] drop partition(dt='2017-01-17');


* 经纬度计算两点距离函数使用（单位：公里）：
       1. add jar /home/inf/wangyu/Distance.jar; //选择临时jar包
       2. create temporary function [自定义函数名] as 'com.distance.udf.Distance'; //创建临时函数

* 将hive查询结果保存在本地：
       1. insert overwrite local directory "/home/inf/wangyu/data"
          row format delimited fields terminated by "\t" 
          sql语句

* hive 增加及修改表字段名称：
       1. ALTER TABLE default.mds_item_inventory_dc ADD COLUMNS(LS03 string);
       2. ALTER TABLE default.mds_item_inventory_dc CHANGE LS02 LS02_num string;

* 本地上传数据到表：
       1. LOAD DATA LOCAL INPATH '[目录]data.txt' OVERWRITE into table default.dim_account_fence_haidian;

* 建表：
      1. CREATE TABLE IF NOT EXISTS default.dim_account_fence_haidian1
        (addres string COMMENT '备注')
         ROW FORMAT DELIMITED
         FIELDS TERMINATED BY '\n';

* json 字符串解析函数：
      1. get_json_object(ext,'$.cash_coupon_money')--$.后面是需要的json键名称

* hive动态分区设置：
      1. set hive.exec.dynamic.partition=true; --开启动态分区
      2. set hive.exec.dynamic.partition.mode=nonstrict;
      --这个属性默认是strict，即限制模式，strict是避免全分区字段是动态的，必须至少一个分区字段是指定有值即静态的，且必须放在最 
 前面。设置为nonstrict之后所有的分区都可以是动态的了
      3. set hive.exec.max.dynamic.partitions.pernode=10000;--这个属性表示每个节点生成动态分区的最大个数，默认是100
      4. set hive.exec.max.dynamic.partitions=100000;--这个属性表示一个DML操作可以创建的最大动态分区数，默认是1000
      5. set hive.exec.max.created.files=150000;--这个属性表示一个DML操作可以创建的最大文件数，默认是100000
         [sql语句]

* hive中 日期格式转化办法：
2014-11-10 和 20141110相互转化的办法：
1.from_unixtime && unix_timestamp
-- 20141110
select from_unixtime(unix_timestamp('2014-11-10','yyyy-mm-dd'),'yyyymmdd') from default.dual;
-- 2014-11-10
select from_unixtime(unix_timestamp('20141110','yyyymmdd'),'yyyy-mm-dd') from default.dual;
2.substr + concat
-- 20141110
select concat(substr('2014-11-10',1,4),substr('2014-11-10',6,2),substr('2014-11-10',9,2)) from default.dual;
-- 2014-11-10
select concat(substr('20141110',1,4),'-',substr('20141110',5,2),'-',substr('20141110',7,2)) from default.dual;

* 获取两时间之间的间隔天数：
   1. datediff([日期],[日期])
