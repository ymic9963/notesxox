# SSH
**Secure Shell** (SSH)

## How To
Make sure SSH is enabled on target device. Then do `ssh user@ip-address` to connect.

## Copy Files
To copy files via SSH do `scp <source> <destination>`. For example `scp file.txt user@1.1.1.1:/dev/home` would copy `file.txt` to the destination's `dev/home` directory.
