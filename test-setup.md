reflector.rb
---

This program reflects packets sent to FAKE_ADDR (10.1.2.4) back to TRUE_ADDR (10.1.2.254); i.e., when the packet contains (source_address, destination_address) = (TRUE_ADDR, FAKE_ADDR), it rewrites the tuple to (FAKE_ADDR, TRUE_ADDR).

Setup:
```
# sysctl -w net.ipv4.ip_forward=1
# ip tuntap add dev rat mode tun user
# ip addr add 10.1.2.254/24 dev rat
# ip link set dev rat up
```

Benchmark:
```
% ./reflector.rb &
% iperf3 -p 5555 -s &
% iperf3 -p 5555 -c 10.1.2.4
```

iperf3 client sends packets to 10.1.2.4:5555. They are rewritten by reflector.rb and are sent back to the iperf server. Packets being sent from the server are rewritten and sent back the same way.