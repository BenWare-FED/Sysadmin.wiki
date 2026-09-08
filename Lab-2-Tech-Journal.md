ad01 network device is set to bridge SYS01034 which is my LAN, the model is Intel E1000, MAC address is BC:24:11:98:38:03.

The default password for the admin account for ad01 vm is not working.

The password was the one from last year, I have updated to the password from this year.

Ip address is configured via the settings > network > Ethernet menu. Network discoverability is turned on.

In order to change the domain of the computer, the menu is in settings > about > Rename this PC (advanced).

Somewhere I made an error so now my firewall name is fw01.benjamin.benjamin.local instead of fw01-benjamin.benjamin.local. Oops

This lab went much smoother than the first one with the only serious problem being the default password for the ad machine not being updated from last year's password but that problem was solved and everything worked as intended after that.

I have already turned the lab in and while double checking everything to fix problems I'm having with Module 2, I discovered that I just hadnt added fw01-benjamin to the dns forward lookup zone. Oops. fw01-benjamin is now pingable via wks01
