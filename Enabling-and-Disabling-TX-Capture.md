### Why?   
If you want to be able to replay traffic on the sensor with `tcpreplay` or `pfsend`, you will need to enable pf_ring to capture transmitted packets.

### To enable TX capture:
```
echo "options pf_ring transparent_mode=0 enable_tx_capture=1 min_num_slots=65534" > /etc/modprobe.d/pf_ring.conf
```

###To disable TX capture:
```
echo "options pf_ring transparent_mode=0 enable_tx_capture=0 min_num_slots=65534" > /etc/modprobe.d/pf_ring.conf
```

### Then:
```
rock_stop 
ifdown [capture interface] 
modprobe -r pf_ring; modprobe pf_ring 
cat /proc/net/pf_ring/info
ifup [capture interface] 
rock_start 
rock_status
```