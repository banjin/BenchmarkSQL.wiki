安装使用BenchmarkSQL:

1.准备环境

   1.1 下载java安装包 jdk-7u80-linux-x64.tar.gz

    wget http://download.oracle.com/otn-pub/java/jdk/7/jdk-7-linux-x64.tar.gz
    tar -zxf jdk-7-linux-x64.tar.gz /opt/jdk7
   1.2 配置java环境
        
    vi /etc/profile # 加入下面环境
    export JAVA_HOME=/opt/jdk7
    export JRE_HOME=$JAVA_HOME/jre
    export CLASSPATH=.:$JAVA_HOME/lib:$JRE_HOME/lib
    export PATH=$JAVA_HOME/bin:$PATH
    # 所有节点
    vi /etc/environment # 添加如下，注意此处无需export关键字
    JAVA_HOME=/opt/jdk7
    # 所有节点
    vi ~/.bashrc # 添加如下
    export JAVA_HOME=/opt/jdk7
    export JRE_HOME=$JAVA_HOME/jre
    export CLASSPATH=.:$JAVA_HOME/lib:$JRE_HOME/lib
    export PATH=$JAVA_HOME/bin:$PATH
    export CLASSPATH=.:./ojdbc6.jar:./ojdbc7.jar:$CLASSPATH 
    # 所有节点
    source /etc/profile
    source /etc/environment
    source ~/.bashrc
    
   1.3 将ORACLE jdbc驱动拷贝到benchmark/run目录
   
   	cp ~/oracle/product/12.1.0/db_1/jdbc/lib/ojdbc6.jar   benchmarksql/run/  
	cp ~/oracle/product/12.1.0/db_1/jdbc/lib/ojdbc7.jar   benchmarksql/run/

2 安装使用BenchmarkSQL

   2.1 解压源码包到/root下
   
   		/root/benchmarksql

   2.2 修改runSQL.sh，加上$CLASSPATH，否则会报oracle驱动CLASS不存在的错误。
   
	   $ vi runSQL.sh  
		myCP="../lib/postgresql-9.3-1101.jdbc41.jar"  
		myCP="$myCP:../dist/BenchmarkSQL-4.1.jar"  
		  
		myOPTS="-Dprop=$1"  
		myOPTS="$myOPTS -DcommandFile=$2"  
		  
		java -cp .:$myCP:$CLASSPATH $myOPTS ExecJDBC  
		  
		$ vi runLoader.sh   
		java -cp .:$CLASSPATH:../lib/postgresql-9.3-1101.jdbc41.jar:../dist/BenchmarkSQL-4.1.jar -Dprop=$1 LoadData $2 $3 $4 $5  
 2.3  修改props.ora
 	
 	$  vi props.ora   
	driver=oracle.jdbc.driver.OracleDriver  
	conn=jdbc:oracle:thin:@{oralce_host_ip}:1521:orcl  
	user=benchmarksql  
	password=benchmarksql
        schema=benchmarksql.  
	
	
 2.4 创建数据库用户
 
	$sqlplus / as sysdba
	SQL> create user benchmarksql identified by "benchmarksql";  
	SQL> grant dba,connect to benchmarksql;  
	SQL> alter user benchmarksql default tablespace users;  

2.5 修改修改benchmarksql建表SQL
	
	create table benchmarksql.history (
	  hist_id  integer not null primary key,
	  h_c_id   integer,
	  h_c_d_id integer,
	  h_c_w_id integer,
	  h_d_id   integer,
	  h_w_id   integer,
	  h_date   timestamp,
	  h_amount decimal(6,2),
	  h_data   varchar(24)
	);

 	# 创建触发器，使得history表主键自增。此操作在sqlplus或者oralce客户端执行，不能放在创建表的文件中，否则造成语法错误。
	CREATE OR REPLACE TRIGGER TEST_ID_SEQ_TRG
	BEFORE INSERT ON "HISTORY"
	FOR EACH ROW
	WHEN (NEW."HIST_ID" IS NULL)
	BEGIN
	  SELECT hist_id_seq.NEXTVAL
	  INTO :NEW."HIST_ID"
	  FROM DUAL;
	END;

3 使用

3.1 创建表

	$  cd benchmarksql/run  
	$  ./runSQL.sh props.ora sqlTableCreates 
3.2 删除表

	$  cd benchmarksql/run  
	$  ./runSQL.sh props.ora sqlTableDrops 
3.3 清除数据

	$  cd benchmarksql/run  
	$  ./runSQL.sh props.ora sqlTableTruncates 
3.4 导入数据

	./runLoader.sh props.ora numWarehouses

压测:

        $ vi runBenchmark.sh  
        java -cp .:$CLASSPATH:../lib/postgresql-9.3-1101.jdbc41.jar:../lib/log4j-1.2.17.jar:../lib/apache-log4j-extras-1.1.jar:../dist/BenchmarkSQL-4.1.jar -Dprop=$1 jTPCC  

         ./runBenchmark.sh props.ora
    


