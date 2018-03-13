# Etcd config

**Browser za etcd**

http://henszey.github.io/etcd-browser/

**Kreiraj docker z etcd-jem:**

`docker run -d -p 2379:2379 --name etcd --volume=/tmp/etcd-data:/etcd-data quay.io/coreos/etcd:latest /usr/local/bin/etcd --name my-etcd-1 --data-dir /etcd-data --listen-client-urls http://0.0.0.0:2379 --advertise-client-urls http://0.0.0.0:2379 --listen-peer-urls http://0.0.0.0:2380 --initial-advertise-peer-urls http://0.0.0.0:2380 --initial-cluster my-etcd-1=http://0.0.0.0:2380 --initial-cluster-token my-etcd-token --initial-cluster-state new --auto-compaction-retention 1 -cors="*"`

**Spremeni ključ preko dockerja:**

`docker exec etcd etcdctl --endpoints //localhost:2379 set /environments/dev/services/customer-service/1.0.0/config/rest-config/string-property test_string`

**Pridobi ključ preko HTTP-ja:**

`Invoke-RestMethod -Method delete -Uri http://localhost:2379/v2/keys/environments/dev/services/ucni-projekt/1.0.0/config/rest-config/string-property -OutFile out.txt`