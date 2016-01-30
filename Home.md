# Welcome to the fs2crm wiki!

mkdir astaxie/
cd astaxie/
git clone https://github.com/astaxie/beego.git
cd ..
mkdir lib/
cd lib/
git clone https://github.com/lib/pq.git
	
cd ..

mkdir yeldars/
cd yeldars/
git clone https://github.com/yeldars/fs2crm.git
go install github.com/yeldars/fs2crm

export BAPPSKZ_FS2_CRM_CDRCRMURL=http://xxx.xxx.xxx.kz:9999/cdr
export BAPPSKZ_FS2_CRM_DBCONNECTION="host=192.168.1.105 dbname=fs user=fs password=fs connect_timeout=10 sslmode=disable"


