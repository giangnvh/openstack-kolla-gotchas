# openstack-kolla-gotchas

Những lỗi đã gặp khi vận hành OpenStack bằng Kolla-Ansible trên production, và cách sửa.
Mỗi bài là một sự cố thật: triệu chứng, nguyên nhân gốc, lệnh kiểm tra, lệnh sửa, bài học.

Viết bằng tiếng Việt, cho cộng đồng OpenStack Việt Nam. Hiện có **88 bài**.

## Môi trường

- OpenStack **2025.1 (Epoxy)**, triển khai bằng **Kolla-Ansible 21.x**, Ubuntu 24.04
- Ceph **Squid 19.2** quản lý bằng cephadm, mô hình **HCI** (compute kiêm OSD, HDD có DB trên SSD + pool SSD)
- HA cho VM: Pacemaker remote + STONITH (IPMI) + Masakari
- Neutron OVN, Prometheus/Alertmanager của Kolla

Phần lớn bài áp dụng được cho bản khác, nhưng hãy đối chiếu phiên bản trước khi chạy lệnh.

## Bài nổi bật

- [Dời/đổi IP mon Ceph trong OpenStack: 4 lớp phải đổi](ceph/doi-ip-mon-ceph-trong-openstack.md) — ceph.conf, connection_info của Nova/Cinder, XML lưu và XML đang chạy (config drive) của libvirt. Thiếu lớp nào là VM hard reboot, soft reboot hoặc live migrate trỏ vào mon đã chết.

## Mục lục

### Ceph (cephadm, OSD, mon, hiệu năng)

- [Dời/đổi IP mon Ceph trong OpenStack ⇒ VM hard reboot/soft reboot trỏ vào mon đã chết, live migrate fail](ceph/doi-ip-mon-ceph-trong-openstack.md)
- [Bật write cache HDD khi OSD đang chạy ⇒ FLUSH bị device-mapper nuốt, mất điện là hỏng OSD](ceph/bat-write-cache-hdd-flush-bi-nuot.md)
- [`bluestore_cache_kv_ratio` thấp hơn default ⇒ HDD rảnh mà OSD vẫn slow op hàng chục giây](ceph/bluestore-cache-kv-ratio-thap-gay-slow-op.md)
- [Compression `aggressive` trên pool HDD ⇒ blob 8K, 90 % bị từ chối, metadata phình](ceph/compression-aggressive-tren-pool-hdd.md)
- [Kéo deep-scrub interval nhưng đặt ở scope `osd` ⇒ `PG_NOT_DEEP_SCRUBBED` không bao giờ hết](ceph/deep-scrub-interval-sai-scope.md)
- [Gỡ label `_admin` của cephadm ⇒ keyring admin trên host bị XOÁ ⇒ probe HA fail, suýt fence node](ceph/go-label-admin-cephadm-mat-keyring-admin.md)
- [`MON_DISK_LOW` dù mon store chỉ vài chục MB ⇒ file tạm trên `/` của node mon](ceph/mon-disk-low-do-file-tam-tren-node-mon.md)
- ["Trần IOPS" tính tay bị sai, và chart IOPS pool có gai hàng chục triệu khi PG remap](ceph/nguong-iops-tinh-tay-sai-va-gai-gia-khi-remap.md)
- [`ceph orch osd rm --replace` ⇒ DB của OSD mới nằm trên HDD dù spec đúng](ceph/orch-replace-dat-db-len-hdd.md)
- [Đặt `osd_op_num_shards` ở scope `osd` ⇒ HDD OSD chạy 8 shard, IOPS 4K thấp bất thường](ceph/osd-op-num-shards-global-giam-iops-hdd.md)
- [SSD treo một lệnh ghi ⇒ `task abort` + device reset, OSD đứng 30 giây mà không alert nào bắt](ceph/ssd-treo-lenh-ghi-osd-dung-30s.md)
- [SSD chứa block.db sắp hỏng ⇒ chuyển DB đi bằng `ceph-volume lvm migrate`, không cần dựng lại OSD](ceph/thay-ssd-block-db-khong-backfill.md)

### HA: Pacemaker, STONITH, Masakari

- [Chạy Ansible chạm vào NIC khi chưa bật maintenance ⇒ Pacemaker fence hàng loạt compute](ha/bat-maintenance-pacemaker-truoc-khi-dong-vao-compute.md)
- [BMC để Power Restore `always-off` ⇒ mất điện hoặc power cycle xong máy không tự bật](ha/bmc-power-restore-always-off.md)
- [BMC máy mới trùng IP với BMC đang chạy ⇒ fence có thể tắt nhầm node (kể cả control)](ha/bmc-trung-ip-fence-nham-node.md)
- [Diễn tập fence mà probe không fail hoặc VM không evacuate ⇒ giả lập lỗi sai cách](ha/dien-tap-fence-ha-cac-bay-khi-gia-lap-loi.md)
- [Fence = reboot mà node kẹt OFF / bị fence lặp ⇒ BMC ít phiên IPMI và hai đường fence chồng nhau](ha/fence-reboot-re-fence-loop-va-bmc-tranh-phien.md)
- [Truyền `crm_mon -X` qua biến môi trường ⇒ vượt 128 KiB, mất toàn bộ metric Pacemaker mà không ai biết](ha/ha-metrics-xml-qua-bien-moi-truong-128kib.md)
- [Build image hacluster riêng ⇒ container fail `sudo: a password is required`](ha/image-hacluster-tu-build-loi-sudo.md)
- [Đặt Masakari `on_maintenance` rồi vá OS ⇒ node vẫn bị fence power-off](ha/masakari-on-maintenance-khong-chan-fence.md)
- [Mất nguồn một node ⇒ Masakari evacuate không qua fence, stonith kẹt `Stopped` không tự hồi](ha/mat-nguon-mot-node-evacuate-khong-qua-fence.md)
- [Resource probe bị đẩy xuống remote node ⇒ `Stopped (not installed)` hoặc deadlock sau fence](ha/probe-ocf-bi-chay-tren-remote-node.md)
- [`reconfigure --tags hacluster` làm remote flap ⇒ Masakari tưởng nhiều node chết, khoá hết host](ha/reconfigure-hacluster-lam-remote-flap.md)
- [`reconfigure --tags hacluster` đặt lại `stonith-enabled=false` ⇒ fence chạy mà VM không được evacuate](ha/reconfigure-hacluster-reset-stonith-enabled.md)
- [Remote node thiếu `reconnect_interval` ⇒ fence xong node boot lại mà không tự vào cluster](ha/remote-thieu-reconnect-interval.md)
- [Bật SBD watchdog trên hacluster của Kolla ⇒ cả 8 node bị softdog reboot](ha/sbd-watchdog-lam-reboot-ca-cum.md)
- [Thêm compute node vào cụm có HA ⇒ các bẫy chỉ lộ khi làm thật](ha/them-compute-node-bay-ha-va-kolla.md)

### Nova / Cinder / Placement

- [Node Cascade Lake vào cụm Broadwell ⇒ không live-migrate được cả hai chiều (do TSX bị tắt)](nova-cinder/cpu-doi-moi-khong-live-migrate.md)
- [`default_volume_type` đặt sai file trong Kolla ⇒ bị bỏ qua im lặng, volume rơi xuống HDD](nova-cinder/default-volume-type-dat-sai-file.md)
- [VM luôn `DataSourceNone` dù config-drive đúng ⇒ image thiếu `ConfigDrive` trong `datasource_list`](nova-cinder/image-cloud-init-thieu-configdrive.md)
- [Bật `enable_prometheus_libvirt_exporter` với image ngoài Kolla ⇒ reconfigure fail exit 127](nova-cinder/libvirt-exporter-ngoai-kolla-fail-127.md)
- [Multi-attach không bật mà không báo lỗi ⇒ extra spec phải đúng chuỗi `<is> True`](nova-cinder/multiattach-extra-spec-sai-chuoi.md)
- [Node 0 VM mà Placement vẫn báo dùng 56 GiB ⇒ allocation mồ côi, `audit --delete` báo thành công nhưng không xoá](nova-cinder/placement-allocation-mo-coi-sau-evacuate.md)
- [`openstack volume qos set` lên spec đang dùng ⇒ đổi SLA của mọi volume type cùng associate](nova-cinder/qos-spec-dung-chung-doi-sla-nhieu-type.md)
- [Node HCI bị fence vì hết RAM ⇒ `reserved_host_memory_mb` không tính OSD và page cache](nova-cinder/reserved-host-memory-mb-hci-bi-fence-vi-het-ram.md)
- [TRIM xong pool không giảm, xoá backup rồi vẫn còn chỗ bị chiếm ⇒ cinder-backup giữ snapshot nguồn](nova-cinder/snapshot-backup-ghim-dung-luong.md)
- [Retype volume đang gắn (swap_volume) làm cả VM đứng 70–104 giây ⇒ QoS librbd tính discard theo byte](nova-cinder/swap-volume-treo-ca-vm-do-qos-discard.md)
- [Node mới pull cùng tag mà ra image khác cả cụm ⇒ tag `2025.1-ubuntu-noble` là tag trôi](nova-cinder/tag-image-kolla-bi-build-lai.md)
- [Chạy `fstrim` mà Ceph không giảm dung lượng ⇒ virtio-blk nuốt TRIM, và số Ceph vốn lớn hơn `df`](nova-cinder/trim-discard-khong-thu-hoi-dung-luong.md)
- [1/5 request trả HTTP 500 vĩnh viễn, HAProxy vẫn UP ⇒ uwsgi worker không nạp được app](nova-cinder/uwsgi-worker-no-python-application-500.md)
- [Volume type "high performance" thiếu `volume_backend_name` ⇒ 57/57 volume nằm trên HDD](nova-cinder/volume-type-thieu-volume-backend-name.md)

### Mạng: Neutron/OVN, bond, VLAN, MTU, SNAT

- [BMC báo `Default Gateway MAC` toàn số 0 ⇒ không có nghĩa là BMC mất mạng](network/bmc-supermicro-default-gateway-mac-toan-0.md)
- [Đổi MTU trên node đang chạy ⇒ NIC reinit, bond mất link, Pacemaker fence node](network/doi-mtu-tai-cho-bond-flap-fence-node.md)
- [Dời DC gỡ "VLAN cũ không dùng nữa" ⇒ mất đường tới BMC, fence chết, HA liệt âm thầm](network/go-vlan-cu-khi-doi-dc-mat-duong-toi-bmc.md)
- [Mọi VM trên một network đều `DataSourceNone` ⇒ network thiếu port metadata của OVN](network/network-thieu-ovn-metadata-port-cloud-init-datasourcenone.md)
- [VM dính security group `default` của project khác (kể cả project đã xoá) ⇒ tra SG theo tên bằng token admin](network/nhieu-khach-chung-security-group-default.md)
- [Đặt `path_mtu` mà VM vẫn MTU 1442 ⇒ Neutron lấy `min()`, và `neutron/neutron.conf` là file chết](network/path-mtu-khong-doi-mtu-vm-va-neutron-conf-file-chet.md)
- [Đổi VLAN/DC xong compute mất Internet im lặng ⇒ rule SNAT persisted còn trỏ tên interface cũ](network/snat-persisted-bam-ten-interface-compute-mat-internet.md)
- [Thêm provider bridge, `reconfigure --tags neutron` chạy xanh nhưng không có bridge ⇒ sai tag](network/them-provider-bridge-reconfigure-neutron-khong-tao-bridge.md)
- [Floating IP / provider network không tới được ⇒ kernel VLAN sub-interface trùng provider VLAN](network/vlan-subinterface-trung-provider-vlan-mat-floating-ip.md)
- [Tunnel tới cụm Ceph backup: Prometheus xanh mà volume backup vẫn chết ⇒ quên đường đi của compute](network/wireguard-toi-cum-backup-phai-snat-ca-compute.md)

### Kolla-Ansible: cấu hình, HAProxy/Keepalived, MariaDB, Keystone

- [Keystone 401 hàng loạt lúc 00:00 Chủ nhật ⇒ hai control cùng xoay fernet key](kolla/fernet-key-hai-node-cung-xoay-keystone-401.md)
- [File trong `/etc/kolla/config` nhìn như có hiệu lực nhưng không bao giờ được đọc ⇒ sai đường dẫn hoặc sai đuôi](kolla/file-config-custom-dat-sai-cho-bi-bo-qua.md)
- [Cấu hình trong `globals.yml` "đã bật" mà không có tác dụng ⇒ Kolla bỏ qua biến lạ không cảnh báo](kolla/globals-yml-bien-la-bi-bo-qua-im-lang.md)
- [Đổi VIP/DC xong, một dịch vụ chết 22 ngày không ai biết ⇒ file HAProxy custom hardcode IP cũ](kolla/haproxy-custom-hardcode-vip-dich-vu-chet-im-lang.md)
- [Node control vừa boot cướp VIP của master lành ⇒ cùng `priority 1` + VRRP multicast](kolla/keepalived-cung-priority-node-moi-boot-cuop-vip.md)
- [`kolla-ansible stop` rồi reboot, container chạy lại hết ⇒ systemd unit vẫn `enabled`](kolla/kolla-ansible-stop-khong-giu-tat-qua-reboot.md)
- [`mariadb-backup` trả exit 0 mà không có file, hoặc fail không log ⇒ chưa bật biến / ProxySQL chưa có user backup](kolla/mariadb-backup-kolla-exit-0-ma-khong-co-file.md)
- [MariaDB `unhealthy`, `DONOR/DESYNCED` cả nửa tiếng ⇒ `mariadb-backup` đang khoá node](kolla/mariadb-backup-lam-node-galera-unhealthy.md)
- [Member không tạo được port với `fixed_ips` ⇒ policy mặc định của Epoxy chỉ cho admin](kolla/member-khong-tao-duoc-port-fixed-ip.md)
- [Mọi VM boot từ volume fail `invalid secret uuid` ⇒ comment cùng dòng bị oslo.config đọc làm giá trị](kolla/oslo-config-comment-cung-dong-nhiem-vao-gia-tri.md)
- [`reconfigure --tags loadbalancer` làm VIP trống ~19 s ⇒ handler không đợi backup sẵn sàng](kolla/reconfigure-loadbalancer-vip-trong-19-giay.md)
- [Container `Up` mà không ai tới được ⇒ `rsync` cả `/etc/kolla` đè config per-host](kolla/rsync-ca-etc-kolla-de-config-per-host.md)
- [Alert critical giả suốt 5 ngày ⇒ sửa file trong `/etc/kolla/config` mà quên `reconfigure`](kolla/sua-config-quen-reconfigure-service-chay-ban-cu.md)

### Giám sát: Prometheus / Alertmanager

- [Viết 9 alert HA mà không cái nào bắn ⇒ file không được load, và metric cũng không tồn tại](monitoring/alert-rule-khong-bao-gio-ban-vi-khong-load-va-khong-co-metric.md)
- [Đặt `repeat_interval` thật lớn để "báo một lần" mà vẫn bị nhắc lại ⇒ vượt data retention 120h](monitoring/alertmanager-repeat-interval-qua-120h-khong-tac-dung.md)
- [Số liệu trên compute gấp đôi, và alert "compute mất kết nối" không bao giờ bắn](monitoring/node-exporter-hai-job-scrape-va-alert-target-down-khong-ban.md)
- [Định đưa Prometheus TSDB lên NFS ⇒ không hỗ trợ, và biến đổi đường dẫn là no-op](monitoring/prometheus-tsdb-khong-dat-len-nfs.md)
- [`LibvirtDown` critical mà libvirt không chết ⇒ scrape timeout vì ổ đĩa chậm ở node khác](monitoring/up-bang-0-khong-co-nghia-dich-vu-chet.md)

### Hệ điều hành / kernel / vá OS

- [Control bị dò mật khẩu SSH hàng trăm nghìn lần/tuần ⇒ chặn bằng `hosts.allow`, đừng bật ufw vội](os/chan-do-mat-khau-ssh-control-bang-tcp-wrappers.md)
- [Ceph `MON_CLOCK_SKEW` kéo dài dù mạng đã thông ⇒ chrony đang slew, phải `makestep`](os/chrony-slew-lech-gio-lon-khong-tu-ve.md)
- [OSD/mon không bind lại được sau restart ⇒ dải cổng ephemeral trùm cổng dịch vụ](os/ip-local-port-range-trum-cong-ceph.md)
- [Vá OS xong OSD chết, VM chết, HA liệt ⇒ needrestart tự restart `containerd`/`corosync`](os/needrestart-tu-restart-containerd-khi-va-os.md)
- [Ping 0% mất gói nhưng TCP timeout 30–40% ⇒ `tcp_tw_recycle=1` sau NAT](os/tcp-tw-recycle-nat-syn-bi-vut.md)

### Quota

- [Bật `count_usage_from_placement` ⇒ VM chờ confirm resize ăn quota gấp đôi](quota/count-usage-from-placement-tinh-quota-gap-doi.md)
- [Sau khi bật unified limits, `openstack quota set` cho Nova trả 200 mà không ghi gì](quota/unified-limits-quota-set-thanh-no-op.md)
- [Bật `UnifiedLimitsDriver` khi thiếu registered limit `servers` ⇒ chặn boot VM toàn cụm](quota/unified-limits-thieu-servers-chan-boot-vm.md)

### Bug Kolla-Ansible 2025.1 và cách vá

- [ProxySQL không start: `KeyError: 'schemaname'` ⇒ script trong image không hiểu rule theo `username`](kolla-bugs/bug-01-proxysql-keyerror-schemaname.md)
- [Keystone crash khi start: `uwsgi: invalid option -- 'D'` ⇒ `-DFOREGROUND` của Apache bị truyền cho uwsgi](kolla-bugs/bug-02-keystone-uwsgi-invalid-option-D.md)
- [MariaDB `unhealthy` dù Galera Synced ⇒ image thiếu `/usr/bin/healthcheck.sh`](kolla-bugs/bug-03-mariadb-healthcheck-sh-not-found.md)
- [Horizon exit ngay sau start: `Permission denied` log uwsgi ⇒ `config.json` thiếu khối `permissions`](kolla-bugs/bug-04-horizon-permission-denied-log.md)
- [Deploy Masakari fail `ProxySQL Error: Access denied` ⇒ role cũ không sinh user/rules ProxySQL (đã fix ở 21.0.0)](kolla-bugs/bug-05-masakari-proxysql-access-denied.md)
- [Override `privileged`/`cap_add` cho Pacemaker không ăn ⇒ handler hacluster không truyền hai tham số này](kolla-bugs/bug-06-hacluster-handler-thieu-cap-add-privileged.md)
- [RabbitMQ `BOOT FAILED ... emfile` sau reboot host ⇒ container chạy với nofile 1024](kolla-bugs/bug-07-rabbitmq-emfile-sau-reboot.md)
- [Horizon 502 chập chờn dù container `healthy` ⇒ uwsgi rò fd, chạm trần 1024](kolla-bugs/bug-08-horizon-502-uwsgi-can-fd.md)
- [`Could not determine the version of the RabbitMQ server` ⇒ kiểm hostname của node trước khi đổ cho transient](kolla-bugs/bug-09-rabbitmq-could-not-determine-the-version.md)
- [Octavia API 500 mọi request: `No module named 'octavia.wsgi'` ⇒ role và image lệch nhau](kolla-bugs/bug-10-octavia-api-no-module-octavia-wsgi.md)
- [cinder-backup `down` nhưng container `healthy`: hết fd khi xoá/tạo nhiều backup song song](kolla-bugs/bug-11-cinder-backup-het-fd.md)

## Quy ước

- IP, hostname và định danh trong bài đã được thay bằng giá trị ví dụ (`10.0.0.0/24`, `203.0.113.0/24`, `192.0.2.0/24`, `control01`, `compute01`…). Thay bằng giá trị của cụm bạn.
- Lệnh có thể làm gián đoạn dịch vụ được ghi rõ. Hãy thử trên môi trường test trước, và đọc mục "Cách kiểm tra" trước mục "Cách sửa".
- Số đo (thời gian, IOPS, latency) là số đo thật trên cụm của tác giả, chỉ để tham khảo.

## Đóng góp

Gặp lỗi tương tự với cách sửa khác, hoặc thấy bài sai? Mở issue hoặc pull request. Xem [CONTRIBUTING.md](CONTRIBUTING.md).

## Giấy phép

Nội dung theo [CC BY 4.0](LICENSE): được chia sẻ, chỉnh sửa, dùng thương mại, miễn ghi nguồn.
Đoạn code/lệnh trong bài dùng tự do, không kèm bảo đảm.
