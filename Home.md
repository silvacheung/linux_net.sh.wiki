# 获取物理网卡列表
ls -l /sys/class/net/ | egrep -v 'virtual|total' | awk '{print $NF}' | awk -F/ '{print $NF}'

# 获取物理网卡mac地址
for i in $(ls -l /sys/class/net/ | egrep -v 'virtual|total' | awk '{print $NF}' | awk -F/ '{print $NF}'); do ip addr show dev $i | awk '/ether/{print $2}'; done
