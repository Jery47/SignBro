# SignBro

SignBro is a signature template manager for **Zimbra 10 Classic**. Users build
reusable HTML signature templates with account placeholders; administrators
apply them to accounts, domains, classes of service (COS) or account attributes,
optionally for a limited date range.

The effective signature is installed as a dedicated native Zimbra signature
named **SignBro**. If native application is not possible (signatures disabled,
template over Zimbra's size limit, no free signature slot), SignBro falls back
to appending the template in the Classic web client.

This repository contains the **binary release archive only**. In the Classic web
client, SignBro is available under **Preferences > SignBro**, just after
Signatures, for users listed in the admin Permissions panel. A user with the
`viewUserSignatures` permission also gets a read-only **Viewer** to check
another account's signature for a chosen date, including a future date.

## Screenshots

### Admin console

![SignBro admin interface](images/interface_admin.png)

### Classic web client — SignBro preferences

![SignBro preferences page](images/interface_classic_user.png)

### Viewer for another account

![Signature viewer for another account and a future date](images/interface_viewer.png)

### Web client — signature policy editor

![Signature policy editor in the web client](images/interface_super_user_1.png)

### Signature template editor

![Signature template editor](images/interface_super_user_2.png)

### Zimlet location for users

![SignBro zimlet location in the web client](images/location_for_user.png)

## Requirements

- Zimbra 10 with the **Classic** web client and admin console.
- Root access on the Zimbra mailbox server.
- `zip` and `unzip` available.
- A valid SignBro license. A 7-day test license is available without a credit
  card: <https://buy.polar.sh/polar_cl_4rResq2wRuKBSzKrdiO2TMGJ9cSmFHGAgW5IG0bpSdZ>

## Installing

### 1. Download and install

Use the automated installer with `wget`:

```bash
wget https://github.com/Jery47/SignBro/releases/download/v1.9.4/signbro-1.9.4.tar.gz -O /tmp/signbro-1.9.4.tar.gz
tar -xzf /tmp/signbro-1.9.4.tar.gz -C /tmp
chmod +x /tmp/signbro-1.9.4/install.sh
sudo /tmp/signbro-1.9.4/install.sh
```

Or with `curl`:

```bash
curl -fL https://github.com/Jery47/SignBro/releases/download/v1.9.4/signbro-1.9.4.tar.gz -o /tmp/signbro-1.9.4.tar.gz
tar -xzf /tmp/signbro-1.9.4.tar.gz -C /tmp
chmod +x /tmp/signbro-1.9.4/install.sh
sudo /tmp/signbro-1.9.4/install.sh
```

The installer only installs files and LDAP zimlet entries. It does **not**
restart Zimbra, enable the zimlets, or grant them to a COS.

### 2. Restart Zimbra

```bash
su - zimbra -c "zmprov fc all"
su - zimbra -c "zmmailboxdctl restart"
```

### 3. Enable and grant the zimlets

Run as the `zimbra` user. Replace `<cos>` with the target Class of Service, for
example `default`:

```bash
su - zimbra
zmzimletctl enable signbro_ui
zmzimletctl acl signbro_ui <cos> grant

zmzimletctl enable signbro_admin
zmzimletctl acl signbro_admin <cos> grant
exit
```

The admin zimlet can also be granted from the admin console:
**Configuration > Class of Service > <cos> > Zimlets**.

### 4. Activate the license

1. Open the admin console.
2. Go to **Tools and Migration > SignBro**.
3. Open the **License** panel, click **Refresh**, then paste the license key and
   click **Activate**.

Data panels stay hidden until a valid license is active.

### 5. Verify the installation

- In the admin console, **Tools and Migration > SignBro** lists Templates,
  Policies and Permissions.
- In the web client, the **SignBro** button is available in the mail toolbar.
- Create a template and a policy, then use **Preview for an account** to verify
  the resolved signature.

## Upgrade

Install the new archive over the existing installation:

```bash
sudo ./install.sh
su - zimbra -c "zmprov fc all"
su - zimbra -c "zmmailboxdctl restart"
```

Templates, policies, permissions, applied state and `license.properties` are
preserved.

## Uninstall

Remove the extension and zimlets while preserving data and configuration:

```bash
sudo ./install.sh -u
su - zimbra -c "zmmailboxdctl restart"
```

To also delete all SignBro data, templates, policies, permissions and license
state:

```bash
sudo ./install.sh -u --purge
```

## License

A 7-day test license is available without a credit card:

<https://buy.polar.sh/polar_cl_4rResq2wRuKBSzKrdiO2TMGJ9cSmFHGAgW5IG0bpSdZ>

Licensing is validated online through Polar. A 7-day local grace period applies
when Polar is temporarily unreachable. SignBro does not include an offline
license bypass.

## Support

- GitHub: <https://github.com/Jery47>
- Email: <jery47_1@proton.me>

See the `README.md` inside the release archive for the full administration,
SOAP API, testing and troubleshooting documentation.
