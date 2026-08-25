# oci-instance-macro

Automatically create an Oracle Cloud Infrastructure (OCI) **Always Free** compute instance and keep trying until it actually works. The script watches for free-tier capacity, launches an ARM (`VM.Standard.A1.Flex`, default **2 OCPU / 12 GB**) or AMD Micro (`VM.Standard.E2.1.Micro`) instance, waits until it reaches `RUNNING`, and relaunches automatically if provisioning fails along the way.

This project is a maintained fork of [mohankumarpaluru/oracle-freetier-instance-creation](https://github.com/mohankumarpaluru/oracle-freetier-instance-creation) with fixes for a real-world problem: OCI can accept a launch request, put the instance in `PROVISIONING`, and then silently kill it when capacity runs out. This version only reports success when the instance is truly `RUNNING`.

## How it works

1. Reads your OCI credentials and configuration from `oci_config` and `oci.env`.
2. Resolves your tenancy, availability domain, subnet, and OS image automatically.
3. Calls `launch_instance` in a loop. `Out of host capacity` and `TooManyRequests` are expected - the script waits `REQUEST_WAIT_TIME_SECS` and retries.
4. Once the API accepts the launch, the script polls the instance until it reaches `RUNNING` (up to 20 minutes).
5. If the instance fails, is terminated, or disappears during provisioning, the script launches a new one automatically.
6. On success it writes the instance details to `INSTANCE_CREATED` and optionally notifies you by Gmail or Discord.

## What you need

- An Oracle Cloud account (free tier is fine)
- Python 3.8 or newer and `pip`
- `git`
- A terminal: PowerShell or cmd on Windows, Terminal on macOS/Linux
- OCI API credentials (created in the OCI console, see below)

## If you don't have an OCI account yet

1. Go to the [Oracle Cloud sign-up page](https://signup.cloud.oracle.com) and create an account.
2. During sign-up you pick a **home region**. This cannot be changed later, and Always Free resources are usually tied to it, so choose the region you actually want to use. Capacity for free ARM instances is much tighter in some regions (for example `ap-tokyo-1` Tokyo) than others.
3. A credit/debit card is required for identity verification, but you stay on the free tier as long as you only use Always Free resources.
4. Your tenancy includes Always Free resources like 2 OCPU / 12 GB of ARM (Ampere A1), two AMD Micro instances, and 200 GB of block storage.

The script itself costs nothing to run - it only makes API calls against your existing tenancy.

## 1. Create your OCI API credentials

The script authenticates with an API key instead of a password.

1. Sign in to the [OCI console](https://cloud.oracle.com).
2. Click your profile icon (top right) and open **My profile**.
3. Under **API keys**, click **Add API key**.
4. Choose *Generate API key pair*, download the **private key** (a `.pem` file), and click **Add**.
5. After adding, the console shows your **fingerprint**, **user OCID**, and **tenancy OCID**. Copy all three.
6. On the profile page you can also open **Tenancy** to find the tenancy OCID, and the **Region** dropdown shows your region identifier (for example `ap-tokyo-1`, `ap-seoul-1`, `us-ashburn-1`).

Now create the config file the OCI SDK will read:

```ini
# oci_config (copy from oci_config.example)
[DEFAULT]
user=ocid1.user.oc1..YOUR_USER_OCID
fingerprint=YOUR_API_KEY_FINGERPRINT
tenancy=ocid1.tenancy.oc1..YOUR_TENANCY_OCID
region=ap-tokyo-1
key_file=/absolute/path/to/oci_api_private_key.pem
```

Keep the private key file and `oci_config` **out of version control** - the included `.gitignore` already excludes them.

On Linux/macOS, tighten permissions:

```bash
chmod 600 oci_config oci_api_private_key.pem
```

## 2. Install the script

Clone the repository and enter the folder:

```bash
git clone https://github.com/worldclasscitizen/oci-instance-macro.git
cd oci-instance-macro
```

**Linux / macOS** - run the setup script once. It creates a virtual environment and installs dependencies:

```bash
./setup_init.sh
```

Or set up manually:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell or cmd)** - create the virtual environment and install dependencies:

```powershell
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Then run the script directly with `python main.py` (see step 5).

## 3. Configure `oci.env`

Copy the example and edit it:

```bash
cp oci.env.example oci.env
```

On Windows use `copy oci.env.example oci.env` in cmd or `Copy-Item oci.env.example oci.env` in PowerShell.

The script rejects values that contain spaces, so use paths without spaces (forward slashes on Windows, e.g. `C:/Users/You/oci-instance-macro/oci_config`).

| Variable | What it does | Default / example |
| --- | --- | --- |
| `OCI_CONFIG` | Path to your `oci_config` file | `oci_config` |
| `OCT_FREE_AD` | Availability domain suffix. Comma-separate multiple suffixes to cycle through them (`AD-1,AD-2,AD-3`). Check which ADs actually exist in your region. | `AD-1` |
| `DISPLAY_NAME` | Instance name shown in the console | `my-free-arm-instance` |
| `OCI_COMPUTE_SHAPE` | Free shape to create | `VM.Standard.A1.Flex` (or `VM.Standard.E2.1.Micro`) |
| `SECOND_MICRO_INSTANCE` | Allow a second AMD Micro instance | `False` |
| `REQUEST_WAIT_TIME_SECS` | Seconds between retries on capacity/rate-limit errors | `60` |
| `SSH_AUTHORIZED_KEYS_FILE` | Your SSH **public** key file injected into the instance. If missing, the script generates a key pair and saves the private key as `<name>_private` in the same folder. | `id_rsa.pub` |
| `OCI_SUBNET_ID` | Leave empty to auto-select the first subnet | *(empty)* |
| `OCI_IMAGE_ID` | Leave empty to auto-select the newest matching image | *(empty)* |
| `OPERATING_SYSTEM` | OS used to pick an image (when `OCI_IMAGE_ID` is empty) | `Canonical Ubuntu` |
| `OS_VERSION` | OS version used to pick an image | `22.04` |
| `ASSIGN_PUBLIC_IP` | Give the instance a public IP (needed for direct SSH) | `true` |
| `BOOT_VOLUME_SIZE` | Boot volume size in GB | `50` |
| `NOTIFY_EMAIL` / `EMAIL` / `EMAIL_PASSWORD` | Optional Gmail notification; use a Gmail **app password** | `False` |
| `DISCORD_WEBHOOK` | Optional Discord notification webhook | *(empty)* |

### OCPU and memory

For the ARM shape the script uses **2 OCPU / 12 GB** by default, which is the current Always Free limit for ARM (Ampere A1) - OCI changed it from 4 OCPU / 24 GB. To change it, edit `main.py` and look for this line:

```python
shape_config = oci.core.models.LaunchInstanceShapeConfigDetails(ocpus=2, memory_in_gbs=12)
```

Keep the totals within the free tier: `ocpus` across all ARM instances you run plus `memory_in_gbs` must stay at or below 2 OCPU / 12 GB. Since the default already uses the full free allowance, you cannot run additional ARM capacity in the same tenancy without raising the shape below the limit.

## 4. Create your SSH key

Generate a key pair for the instance **before** running the macro:

```bash
# Linux / macOS
ssh-keygen -t ed25519 -C "you@example.com" -f ~/.ssh/oci_arm_key
```

```powershell
# Windows PowerShell
ssh-keygen -t ed25519 -f C:\Users\You\.ssh\oci_arm_key
```

Point `SSH_AUTHORIZED_KEYS_FILE` in `oci.env` at the **`.pub`** file (e.g. `~/.ssh/oci_arm_key.pub` or `C:/Users/You/.ssh/oci_arm_key.pub`). The private key stays on your machine - never upload it anywhere.

If you leave the path empty or the file doesn't exist, the script generates a key pair automatically, but make sure you copy the private key to a safe place before terminating the VM that runs the script.

## 5. Run the macro

**Linux / macOS** - start it (first run installs dependencies):

```bash
./setup_init.sh
```

On later runs, use `rerun` so it skips the installation steps:

```bash
./setup_init.sh rerun
```

To keep it running even after you close the terminal:

```bash
nohup ./setup_init.sh rerun > macro_run.out 2>&1 &
```

**Windows** - activate the virtual environment and run the Python script from the repository folder:

```powershell
.venv\Scripts\activate
python main.py
```

Keep the window open while it works, or use `Start-Process python -ArgumentList "main.py"` to run it in the background.

**What you should see:** the script logs each attempt to `launch_instance.log`. While capacity is unavailable you'll see repeated `Out of host capacity` or `TooManyRequests` entries - that is normal, it means the macro is doing its job and waiting for a free slot. When the API accepts a launch, the log shows a `Response object` and the script then polls the instance state. The macro finishes successfully only when the instance is `RUNNING`, and writes the details to `INSTANCE_CREATED`.

Watch progress:

```bash
# Linux / macOS
tail -f launch_instance.log
```

```powershell
# Windows PowerShell
Get-Content launch_instance.log -Wait -Tail 20
```

## 6. Connect to your instance

1. Open the OCI console and go to **Compute -> Instances**.
2. Find your instance and copy its **public IP** (you must have `ASSIGN_PUBLIC_IP=true`).
3. Connect with SSH using the private key that matches the public key you configured:

```bash
ssh -i ~/.ssh/oci_arm_key ubuntu@YOUR_INSTANCE_PUBLIC_IP
```

```powershell
ssh -i C:\Users\You\.ssh\oci_arm_key ubuntu@YOUR_INSTANCE_PUBLIC_IP
```

The default username for Ubuntu images is `ubuntu` (Oracle Linux images use `opc`). If the connection times out, check that your VCN's security list allows inbound TCP port 22.

Once you're in, a good starting point:

```bash
sudo apt update && sudo apt upgrade -y
nproc && free -h && df -h
```

## Why it might take a long time

Free-tier ARM capacity is shared by all OCI users and is heavily contended in popular regions - Tokyo (`ap-tokyo-1`) is a well-known example. `Out of host capacity` during off-peak hours is common and does **not** mean your configuration is wrong. Some tenancies also have only a single availability domain, so `AD-2`/`AD-3` may simply not exist for you. The macro handles all of this automatically: it retries forever, rotates through the ADs you list, and only stops when an instance is truly running.

## Troubleshooting

| Log / symptom | Meaning | What to do |
| --- | --- | --- |
| `Out of host capacity` | No free capacity right now | Nothing - the macro retries automatically |
| `TooManyRequests` | You're being rate-limited | Nothing - it waits and retries |
| `LimitExceeded` | Free-tier limit reached | Check for existing instances and terminate unused ones |
| `InvalidParameter` | Wrong image/subnet/OCID | Verify `oci_config`, `oci.env`, and the OCIDs you entered |
| `NotAuthorizedOrNotFound` | Auth failure | Re-check user OCID, fingerprint, tenancy, `key_file` path, and file permissions |
| `Instance created but SSH fails` | Network or key issue | Confirm a public IP was assigned, port 22 is open, and you're using the correct private key and username |

## Security notes

- `oci_config`, `oci.env`, private keys (`.pem`, `.key`), and generated SSH keys are all covered by `.gitignore` - never force-add them.
- Use an API key dedicated to automation, and revoke it from the OCI console if you suspect it leaked.
- The script needs API access to read identity/network/image data and launch instances. If you use custom IAM policies, grant only the required permissions.
- Gmail notifications use an **app password**, never your normal account password.

## License

MIT - see [LICENSE](LICENSE). This project is derived from [mohankumarpaluru/oracle-freetier-instance-creation](https://github.com/mohankumarpaluru/oracle-freetier-instance-creation), which is also MIT licensed.
