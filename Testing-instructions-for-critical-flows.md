### Register Distributor

**Test Steps**

1. Open Site
https://distributorplugin.com/
2. Navigate to Download the Plugin section
3. Enter necessary detail

**Expected Result**

1. Receive the mail on the entered email id
2. Will receive the Registration Key via email

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/51b77e91-0e52-406d-a8e2-9db2d9c43e75)

</details>

---

### Can activate the plugin without any error

**Test steps:**
1. Download the Plugin from Distributor
2. Install the plugin zip in the Plugin Uploader screen of the store

https://github.com/10up/distributor
https://distributorplugin.com/

**Expected Result**

The plugin should be installed and activated without any error or trouble

---

### Check distributor extension related tabs and settings should appear

**Test steps:**

1. Goto Wp-admin
2. Navigate the Distributor tab


**Expected Result**

Distributor tabs should appear as expected.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/e1375e79-c814-4261-8ce8-c53452a79592)

</details>

---

### Setting > Override Author Byline

**Test steps**

1. Go to wp-admin
1. Navigate to distributor > settings
1. check mark for enable/disable
1. save changes

**Expected Result**

If enabled For linked distributed posts, replace the author name and link with the original site name and link.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/7350f85d-aae4-42ce-8bf0-401563da5e01)

</details>

---

### Setting > Media Handling

**Test steps**

1 Go to wp-admin
2. Navigate to distributor > settings
3. Select > Process the featured image only (default)
4. Save changes

**Expected Result**

It should be distributed feature image only

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/84ee62d5-8066-4276-af29-7759d8cab560)

</details>

---

### Setting > Registration Key

**Test steps**

1. Enter the email and registration key which you've received by email (step 1)

**Expected Result**

Verify that the entered email and registration key combination correspond to the provided registration details.

---

### External Connection > Authentication method > username / password

**Test steps**

1. Go to wp-admin
2. Navigate to distributor > external connection
3. Click on "Add new"
4. Enter external connection name
5. Enter site name for connection (make sure site installed distributor plugin)
6. Click on authorization connection
7. Clik on "manually setup connection" if you want to setup mannuly"

**Expected Result**

Should be able to access the External Connection settings without errors, and the status should be verified.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/299fbca2-4271-4f09-adc5-08e567d22674)

</details>

---


### External Connection > Authentication method > [wordpress.com](http://wordpress.com/) application

**Test steps**

1. Go to wp-admin
2. Navigate to distributor > external connection
3. Click on "Add new"
4. Enter an external connection name
5. Enter the site name for the connection (make sure the site installed the distributor plugin)
6. Select authentication method ( username/password)
7. Click on the authorization connection
8. Clik on "manually setup connection" if you want to setup manually"

**Expected Result**

Should be able to access the External Connection settings without errors, and the status should be verified.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/c1f8bf73-ed37-4900-9d1e-90449fc8af98)

</details>

---

### Distribute post

**Test steps:**

1. Goto wp-admin dashboard
2. Goto post
3. Create a new post
4. Select distribute post
5. Select the connected site
6. click on distribute post


**Expected Result**

The post should be distributed to the connected site.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/10up/distributor/assets/67687255/06b34042-39cb-482a-aeee-fd11d372798c)

</details>

---

### Uninstall distributor 

**Test Case 1 – Constant Prevents Deletion**
* Precondition: DT_REMOVE_ALL_DATA not defined
* Test Steps: Install → Add Distributor options data → Deactivate & Uninstall
* Expected Result: Data remains in DB, nothing is deleted


**Test Case 2 – Options Deleted on Uninstall**
* Precondition: DT_REMOVE_ALL_DATA = true
* Test Steps: Install → Add Distributor options data → Deactivate & Uninstall
* Expected Result: Distributor entries in options table are deleted, unrelated data untouched


**Test Case 3 – Posts & Meta Preservation**
* Precondition: DT_REMOVE_ALL_DATA = true
* Test step: Steps: Add posts (Subscriptions + other posts) → Uninstall plugin
* Expected Result: Only Subscriptions-related posts/meta deleted, other posts remain


**Test Case 4 - Modal on Deactivation**
* Test Steps: Go to Plugins → Deactivate Distributor
* Expected Result: Modal confirmation appears


**Test Case 5 – No Modal on Sub-Sites**
* Precondition: Multisite active
* Test Steps: On sub-site plugin screen → Deactivate Distributor
* Expected Result: Modal does not appear		
		


<details>
  <summary>Video</summary>

https://github.com/user-attachments/assets/1d365396-8675-4be5-8146-301bcb141895

</details>

