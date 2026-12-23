# MariaDB `unhealthy` dù Galera Synced ⇒ image thiếu `/usr/bin/healthcheck.sh`

> **Môi trường:** OpenStack 2025.1 (Epoxy) · Kolla-Ansible 2025.1/21.x · Ubuntu 24.04 · image `quay.io/openstack.kolla/*:2025.1-ubuntu-noble` · **Mức độ:** thấp · **Gặp lần đầu:** 04/2026

**Trạng thái upstream:** nguồn chưa ghi nhận image đã có file; cần workaround. Kiểm lại trên image mới trước khi vá.

## Triệu chứng
`docker ps` báo mariadb `(unhealthy)`, cluster vẫn phục vụ bình thường:
```
ExitCode: 127
Output: /bin/sh: 1: /usr/bin/healthcheck.sh: not found
```

## Nguyên nhân gốc
Healthcheck do kolla-ansible đặt là `/usr/bin/healthcheck.sh --defaults-file /etc/mysql/healthcheck.cnf --connect --galera_online`, nhưng image `mariadb-server:2025.1-ubuntu-noble` không có file này. Chỉ ảnh hưởng hiển thị, nhưng gây nhiễu giám sát.

## Cách kiểm tra
```bash
docker inspect mariadb --format '{{json .State.Health}}'
docker run --rm --entrypoint ls quay.io/openstack.kolla/mariadb-server:2025.1-ubuntu-noble /usr/bin/healthcheck.sh
```

## Cách sửa
```dockerfile
FROM quay.io/openstack.kolla/mariadb-server:2025.1-ubuntu-noble
COPY --chmod=0755 healthcheck.sh /usr/bin/healthcheck.sh
```
```bash
#!/bin/bash
set -eo pipefail
defaults_opt=""; do_connect=0; do_galera=0
while [[ $# -gt 0 ]]; do
    case "$1" in
        --defaults-file)         defaults_opt="--defaults-file=$2"; shift 2 ;;
        --defaults-file=*)       defaults_opt="--defaults-file=${1#*=}"; shift ;;
        --defaults-extra-file)   defaults_opt="--defaults-extra-file=$2"; shift 2 ;;
        --defaults-extra-file=*) defaults_opt="--defaults-extra-file=${1#*=}"; shift ;;
        --connect)               do_connect=1; shift ;;
        --galera_online)         do_galera=1; shift ;;
        *)                       shift ;;
    esac
done
MYSQL_CMD=(mariadb $defaults_opt -N -B)
[ "$do_connect" -eq 1 ] && "${MYSQL_CMD[@]}" -e "SELECT 1" > /dev/null
if [ "$do_galera" -eq 1 ]; then
    state=$("${MYSQL_CMD[@]}" -e "SHOW STATUS LIKE 'wsrep_local_state'" | awk '{print $2}')
    if [ "$state" != "4" ]; then
        echo "Galera not synced (wsrep_local_state=$state)" >&2
        exit 1
    fi
fi
exit 0
```
Build, phân phối sang các control, rồi:
```bash
kolla-ansible deploy-containers -i /etc/kolla/multinode --tags mariadb
```
Rollback: pull lại image gốc và chạy lại lệnh trên.

## Tham khảo
- https://opendev.org/openstack/kolla/src/branch/stable/2025.1/docker/mariadb/mariadb-server
- https://bugs.launchpad.net/kolla/+bugs?field.searchtext=mariadb+healthcheck
