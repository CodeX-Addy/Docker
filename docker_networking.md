## To create a network (default bridge)
docker network create my-network

## Short Demo
docker network create my-network

docker run --network my-network --name container1 -d alpine sleep 1800

docker run --network my-network --name container2 -d alpine sleep 1800

docker exec -it container2 ping container1

## To make host network

docker run --network host -d nginx

## To make none network

docker run --network none -d alpine sleep 3600

## To create macvlan

docker network create -d macvlan --subnet=192.168.1.0/24 --gateway=192.168.1.1 -p parent=eth0 my-macvlan
