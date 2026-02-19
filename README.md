# Network Bridge for Linux KVM
Create the bridge using nmcli (recommended method)

<pre>
Perform as root
  
# 1a. Create the bridge interface itself (no IP yet)
nmcli con add type bridge ifname br0 con-name bridge-br0 stp no

# 1b. **with explicit MAC**
nmcli con add type bridge ifname br0 con-name bridge-br0 \
    bridge.mac-address 01:be:93:16:bf:0b bridge.stp no ipv4.method auto

# 2. Enslave the physical interface (eth0) to the bridge
nmcli con add type bridge-slave ifname eth0 master br0 con-name bridge-slave-eth0

# 3. (Optional but usually wanted) Copy the current IP/DHCP from eth0 → br0
#    First check your current eth0 connection name:
nmcli con show

# Usually it's something like "Wired connection 1" or "eth0" or similar.
# Then modify the bridge connection to use DHCP (or static if you prefer):
nmcli con mod bridge-br0 ipv4.method auto ipv6.method ignore

# If you have static IP on eth0, instead use:
# nmcli con mod bridge-br0 ipv4.method manual ipv4.addresses 10.0.0.50/24 ipv4.gateway 10.0.0.1 ipv4.dns "8.8.8.8 8.8.4.4"

# 4. Bring down the old eth0 connection (very important!)
# Replace "eth0" or "Wired connection 1" with your actual connection name from nmcli con show
nmcli con down "Wired connection 1"   # or whatever your eth0 connection is named

# 5. Activate the bridge
nmcli con up bridge-br0



Step-by-step rollback procedure

nmcli con down bridge-br0
nmcli con down bridge-slave-eth0   # optional, usually already down after master is down

nmcli con delete bridge-br0
nmcli con delete bridge-slave-eth0

nmcli con up "Wired connection 1"
</pre>

