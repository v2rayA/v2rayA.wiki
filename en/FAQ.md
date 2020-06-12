1. **Query is too slow using DoH**

   See issue: <https://github.com/mzz2017/V2RayA/issues/26>

5. **How do I control the life cycle of v2raya service after installation?**

   ```shell
   # autostart on boot / cancel autostart / start service / stop service / restart service / view status
   systemctl enable/disable/start/stop/restart/status v2raya
   # view logs
   journalctl -u v2raya
   ```

   If systemctl command not exist, replace it with service. For example, `service v2raya restart`。

6. **What if I forget my password or want to change it?**

   ```bash
   sudo v2raya --reset-password
   ```
   
5. **How can I make docker traffic also proxied?**

   Just turn on enhanced mode. (v0.7.1.1+)

   With enhanced mode on, v2rayA will proxy all TCP traffic, including docker traffic, but will not proxy UDP traffic. Preventing dns pollution will be achieved by intercepting the polluted domain and resolving it remotely.
