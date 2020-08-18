cassandra using docker:

docker run -p 9042:9042 -e DS_LICENSE=accept --name my-dse -d datastax/dse-server:6.7.1 -k

maven installing steps:

https://mkyong.com/maven/install-maven-on-mac-osx/

landoop docker command:

docker run -h 0.0.0.0 -p 2181:2181 -p 3030:3030 -p 8081-8083:8081-8083 -p 9092:9092 -p 9581-9585:9581-9585  landoop/fast-data-dev:cp3.3.0