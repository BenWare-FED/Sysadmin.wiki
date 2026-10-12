Local path: C:\Shares\Sales

Remote path: \\FS01-benjamin\Sales

How to make a group policy to map a drive to a remote share:

1. Open Server manager and then Group Policy Management from the tools tab in the top right hand corner

2. Right click on the OU where you want the policy to be created and select "Create a GPO in this domain, and Link it here..."

3. Name your policy and press ok, then left click on the OU you right clicked earlier

4. Right click on the policy you created and click edit to open Group Policy Management Editor

5. Go to User Configuration -> Preferences -> windows Settings -> Drive Maps

6. Right Click on Drive Maps and select New -> Mapped Drive

7. Select the appropriate action, If this is an unused drive on all the systems, you can select create

8. Location should be set to where you want the drive to lead to ex: \\fs01-benjamin\Sales

9. Make sure the Reconnect box is checked

10. Either specify a drive letter or let it be automatically decided

11. Make sure both boxes at the bottom are set to No change

12. Select the "Common" tab at the top next to general and turn on Item-level targeting

13. Click the Targeting... button and select New Item -> Security Group and enter the names of the desired groups

14. Press OK, then Apply and Ok, you should now see the mapped drive in the Drive Maps menu in User Configuration

15. To ensure the policy was successful in creation and deployment, go to a target computer and either restart it or use gpupdate /force in the terminal and then check to make sure you have access to the drive

Reference:
https://netwrix.com/en/resources/blog/map-network-drives-or-shared-folders-using-group-policy-in-8-easy-steps/
