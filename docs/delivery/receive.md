# Receive a delivery

This guide is for anyone expecting an accsyn delivery or upload request.

A delivery link can represent anything from a single file to a **large folder with many files at terabyte scale**. Using the Desktop App, the download runs in the background over the secure, accelerated [ASC](/whitepaper/) protocol — with folder support and resume if the transfer is interrupted.

*Note: If you were granted access to a shared folder or collection instead, see [Access shared folders](/collaboration/access/).*

This video shows how to download a delivery:

<iframe width="560" height="315" src="https://www.youtube.com/embed/kckfWz6TNgA" title="accsyn Delivery introduction" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


If you expect a delivery, check your email for a message from accsyn:

![](/assets/delivery_receive-17799457e794.png)

Click **Download now** (or **Upload now** for an upload request) to open the delivery in your browser.

If you did not receive an email, check spam filters. You can also open <https://accsyn.io>, sign in with the email address the delivery was sent to, and find it under **Downloads**.


### Using accsyn for the first time

If you do not have an accsyn account yet, register one.

You can sign up with email or sign in with Google (recommended when applicable).

### Public link

You can also access a delivery through a link, sent to you outside the accsyn platform. Anyone with a accsyn account can access a public link

Example of a public link:

```html
https://accsyn.io/downloads/ze3JupqQkc8wxEL6
```

### Password protection

A link can be password protected, enter the secret password to have it unlock.

### Anonymous access

Anonymous deliveries does not require a login to access - anyone with the link can anonymously download the delivery.

### Downloading the delivery

After you sign in, you see the delivery view with the package contents. You can also open it anytime from **Downloads** in the left menu.

Click **DOWNLOAD NOW**:

**Desktop App is the default.** Transfers use the accsyn Desktop App over the secure, accelerated ASC protocol — background download, full folder support (including very large packages), and resume if interrupted.

You do **not** need to pick a method every time. The first time you transfer, you are guided to install and use the app (if it is not already installed). After that, downloads continue with the Desktop App unless you change the method.

#### Switching to browser download (fallback)

If you cannot use the Desktop App (for example install policy, locked-down machine, or a very small single-file package), switch manually to browser transfer:

1. On the delivery page, use the transfer-method hint (for example **Download using desktop app, switch to browser**).
2. Or, when asked how to proceed, choose **Switch to browser**.

![](/assets/delivery_receive_switch_browser.png)

*Screenshot of browser transfer confirmation.*

Browser download is secure but not accelerated or resumable like ASC. Web browsers also do not download multiple files or folders natively — for multi-file packages, accsyn may ZIP the delivery first (slow and size-limited for large folders). Prefer the Desktop App whenever you can.

After the method is set, you are asked where to save. Confirm to start the download:

![](/assets/delivery_receive_downloading.png)

*Screenshot of a delivery being downloaded.*

*Notes:*

- *Desktop App (default) — you can close the browser and reopen it later to check progress. If you log out of the computer or quit the app, the transfer pauses and resumes when you sign in and start the app again.*
- *Browser download (fallback) — do not close or reload the page until the transfer finishes.*

### Upload to a request

For an upload request, you see files already uploaded (by you or others) and an **UPLOAD NOW** button. The same policy applies: the **Desktop App is the default**; switch to browser only if you cannot use the app. Large folder trees are still best handled with the Desktop App and ASC.

#### Dropping files in the browser while app transfer is selected

If your preference is still Desktop App and you drop files onto the upload area in the browser, accsyn does **not** silently switch to browser upload. Instead the Desktop App opens a drop dialog — **drop the same files again in that app window** to start the upload over ASC. To upload entirely in the browser without the app, switch to browser transfer first (see above), then drop or browse for files.

Upload requests also appear under **Uploads** in the left menu.

Watch this video on actioning an upload request:

<iframe width="560" height="315" src="https://www.youtube.com/embed/xq-9C-GL6lQ" title="accsyn Delivery introduction" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Watch a stream

Streams are part of the Media Vault: watch a movie in the browser with no extra software. Open the stream from the email, then click the green play button on the VOD media file.

All streams shared with you are listed under **Watch** in the left menu.

If the sender included downloadable files with the stream, download them the same way as a normal delivery.

### Automatic download with a User server

If you receive deliveries regularly (for example a cinema, showroom, or office drop-off machine), install accsyn as a **User server** (daemon/service) and set a local download folder for that host. Deliveries sent to your account are then downloaded automatically over ASC while the machine is on — without opening the Desktop App or staying logged into an interactive session.

See [Hosts](/admin/hosts/) for daemon install and automated delivery setup.

### Troubleshooting a delivery

If download or upload fails, start with the transfer log — click the log icon on the right of the transfer:

![](/assets/delivery_receive-ec1f4aa02893.png)

Common issues:

- **Cannot install the app (permissions or policy)** — The Desktop App does not require administrator rights to install, but local policy may still block it. Ask IT to whitelist the application. If that is not possible, use browser delivery for smaller packages.
- **App cannot connect, or transfers are interrupted** — Local antivirus or firewall software may interfere. Ask IT to whitelist the accsyn executable and allow Internet communication. ASC uses TCP ports starting at 45190 and upwards.
- **App cannot write the file** — Disk may be full, the destination folder may deny write access, or antivirus may block writes. Check free space and ask IT to whitelist accsyn for the download location.

Still stuck? Contact support via chat or email.
