1. **Query is too slow using DoH**

   See issue: <https://github.com/mzz2017/V2RayA/issues/26>

4. **Unable to access some websites in GFWList mode**

   h2y/gfwlist may lost some sites after updating, such as google.com.hk, resulting in inaccessibility. It is not recommended to update if the old version of gfwlist works right. Moreover, gfwlist mode is not recommended.
   
5. **How do I control the life cycle of v2raya service after installation?**

   ```shell
   # autostart on boot
   systemctl enable v2raya
   # cancel autostart
   systemctl disable v2raya
   # start service
   systemctl start v2raya
   # stop service
   systemctl stop v2raya
   # restart service
   systemctl restart v2raya
   # view status
   systemctl status v2raya
   # view logs
   journalctl -u v2raya
   ```

   If systemctl command not exist, replace it with service. For example, `service v2raya restart`。

6. **What if I forget my password or want to change it?**

   ```bash
   sudo v2raya --reset-password
   ```
   
5. **I setup V2RayA on the router. Every time I visit demo, I am informed to input the service address and switch the alternate website. How can I solve it?**

   If you visit https website [https://v2raya.mzz.pub](https://v2raya.mzz.pub/) and jump to the alternate website every time, visiting alternate website [http: //v.mzz.pub](http://v.mzz.pub/) directly next time is a good idea.

   What's more, You can also deploy GUI on the router.
