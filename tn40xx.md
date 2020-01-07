1. Get the latest `vendor-drop` branch from [acooks/tn40xx-driver](https://github.com/acooks/tn40xx-driver).
2. Find the current HDR filename for **TN9710P** explained in the `Readme` file, e.g. `x3310fw_0_3_4_0_9445.hdr`.
3. Put the file in the repo root.
4. Add execute rights to `mvidtoh.sh`.
5. Put the whole repo in the `tn40xx-<branch version>` directory.
6. Gzip the directory as `tn40xx-<branch version>.tar.gz`.
7. Paste the file into the corresponding Noobuntu ticket as a comment.
8. Update the link in `drivers/vars/main.yml`. 