cassandra using docker:

docker run -p 9042:9042 -e DS_LICENSE=accept --name my-dse -d datastax/dse-server:6.7.1 -k

