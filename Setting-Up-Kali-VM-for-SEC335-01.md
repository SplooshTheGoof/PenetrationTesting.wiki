### Step 1 - Re-configuring Crenentials

Change the default password using the command "passwd" as seen in below image

### Step 2 - Install WireGuard 

Install WireGuard using the command "sudo apt install wireguard" and say 'Y' when prompted.

### Step 3 - Configure WireGuard 

1. Copy the "wg0.conf" configuration file from the desktop to wireguard via the cp command, "sudo cp ~/Desktop/wg0.conf /etc/wireguard/"
2. Initialize the interface with using wg-quick, do this with the command "sudo wg-quick up wg0"
3. Run "sudo wg" to see if connection is established    

### Step 4 - Test if WireGuard is working

Navigate to 'http://10.0.5.20" to test if WireGuard interface is properly working