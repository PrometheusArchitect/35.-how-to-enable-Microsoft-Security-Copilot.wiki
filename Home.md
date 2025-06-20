<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a no-nonsense summary of how to <strong>enable Microsoft Security Copilot</strong>:</p>
<hr>
<h2>🛠️ Step 1: Provision Security Compute Units (SCUs)</h2>
<p>You need SCUs before you can use Security Copilot. You can provision them <strong>in Security Copilot</strong> (recommended) or <strong>in the Azure portal</strong>:</p>
<ul>
<li>
<p><strong>Option A – In the Security Copilot portal</strong>:</p>
<ol>
<li>
<p>Sign in at <strong>securitycopilot.microsoft.com</strong> as an Azure subscription owner or contributor.</p>
</li>
<li>
<p>Click <strong>Get started</strong>.</p>
</li>
<li>
<p>Choose your Azure subscription, resource group, a name for your capacity, prompt evaluation region, number of SCUs (min 1, max 100), and optional overage units (recommended: 3 SCUs + unlimited overage).</p>
</li>
<li>
<p>Accept terms and deploy – provisioning takes a few minutes. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>)</p>
</li>
</ol>
</li>
<li>
<p><strong>Option B – In the Azure portal</strong>:</p>
<ol>
<li>
<p>Sign in to Azure.</p>
</li>
<li>
<p>Search for <strong>Security Copilot</strong>, go into <strong>Resource groups</strong>, and then <strong>Microsoft Security Copilot</strong> → <strong>Create</strong>.</p>
</li>
<li>
<p>Set subscription, resource group, name, region, SCU count, and overage.</p>
</li>
<li>
<p>Review + Create.</p>
</li>
<li>
<p>Finish setup in the Security Copilot portal. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>)</p>
</li>
</ol>
</li>
</ul>
<p><strong>Billing works by the hour</strong>—provisioned SCUs are billed hourly, overage by usage. Monitor your usage to optimize provisioning. </p>
<hr>
<h2>Step 2: Configure the Default Environment</h2>
<p>Once capacity is provisioned, you must attach it to a Security Copilot <strong>environment</strong>:</p>
<ol>
<li>
<p>In Security Copilot, associate the resource you created (if done via Azure).</p>
</li>
<li>
<p>Create a <strong>workspace</strong>: name it per Azure naming rules.</p>
</li>
<li>
<p>Choose whether to log admin/user/system actions.</p>
</li>
<li>
<p>Set your <strong>data-sharing preferences</strong>.</p>
</li>
<li>
<p>Assign access <strong>roles</strong> to users or groups.</p>
</li>
<li>
<p>Confirm details and click <strong>Finish</strong>. The creator becomes the default workspace owner. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>, <a href="https://learn.microsoft.com/en-us/copilot/security/faq-security-copilot?utm_source=chatgpt.com" title="Microsoft Security Copilot Frequently Asked Questions">learn.microsoft.com</a>)</p>
</li>
</ol>
<hr>
<h2>Step 3: Optional – Enable Plugins/Data Sources</h2>
<p>To unlock full functionality (e.g., Intune, Defender XDR, Sentinel), enable plugins:</p>
<ol>
<li>
<p>In Security Copilot, click <strong>Sources</strong> in the prompt bar.</p>
</li>
<li>
<p>Toggle desired plugins (e.g., Intune).</p>
</li>
<li>
<p>Ensure you have proper <strong>RBAC permissions</strong> (like Intune Administrator or Security Admin). (<a href="https://learn.microsoft.com/en-us/copilot/security/faq-security-copilot?utm_source=chatgpt.com" title="Microsoft Security Copilot Frequently Asked Questions">learn.microsoft.com</a>, <a href="https://learn.microsoft.com/en-us/intune/intune-service/copilot/security-copilot?utm_source=chatgpt.com" title="Security Copilot in Microsoft Intune">learn.microsoft.com</a>)</p>
</li>
</ol>
<hr>
<h2>Step 4: Kick Off &amp; Best Practices</h2>
<ul>
<li>
<p><strong>Recommended start</strong>: provision ~3 SCUs + unlimited overage for initial testing. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>)</p>
</li>
<li>
<p>Monitor usage via built-in <strong>dashboard</strong> to adjust capacity. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>)</p>
</li>
<li>
<p><strong>Assign roles</strong> to control who can use and configure Copilot. (<a href="https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com" title="Get started with Microsoft Security Copilot">learn.microsoft.com</a>)</p>
</li>
</ul>
<hr>
<h3>✅ TL;DR</h3>

Task | Who does it? | Where it’s done
-- | -- | --
Set up SCUs | Subscription owner/contributor | Security Copilot or Azure portal
Create workspace environment | Same as above | Security Copilot portal
Enable data-source plugins | Security Admin/Intune Admin | Security Copilot portal
Assign user roles & permissions | Workspace owner/Security Admin | Security Copilot portal


<hr>
<p>With SCUs provisioned, a workspace created, and plugins enabled—your Security Copilot will be fully operational. Keep a close eye on your usage dashboard and role assignments to maintain security and cost control.</p>
<p>Need a walkthrough for plugin setup or grants? Happy to go there next.</p></body></html><!--EndFragment-->
</body>
</html>Here’s a no-nonsense summary of how to **enable Microsoft Security Copilot**:

---

## 🛠️ Step 1: Provision Security Compute Units (SCUs)

You need SCUs before you can use Security Copilot. You can provision them **in Security Copilot** (recommended) or **in the Azure portal**:

* **Option A – In the Security Copilot portal**:

  1. Sign in at **securitycopilot.microsoft.com** as an Azure subscription owner or contributor.
  2. Click **Get started**.
  3. Choose your Azure subscription, resource group, a name for your capacity, prompt evaluation region, number of SCUs (min 1, max 100), and optional overage units (recommended: 3 SCUs + unlimited overage).
  4. Accept terms and deploy – provisioning takes a few minutes. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1])

* **Option B – In the Azure portal**:

  1. Sign in to Azure.
  2. Search for **Security Copilot**, go into **Resource groups**, and then **Microsoft Security Copilot** → **Create**.
  3. Set subscription, resource group, name, region, SCU count, and overage.
  4. Review + Create.
  5. Finish setup in the Security Copilot portal. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1])

**Billing works by the hour**—provisioned SCUs are billed hourly, overage by usage. Monitor your usage to optimize provisioning.&#x20;

---

## Step 2: Configure the Default Environment

Once capacity is provisioned, you must attach it to a Security Copilot **environment**:

1. In Security Copilot, associate the resource you created (if done via Azure).
2. Create a **workspace**: name it per Azure naming rules.
3. Choose whether to log admin/user/system actions.
4. Set your **data-sharing preferences**.
5. Assign access **roles** to users or groups.
6. Confirm details and click **Finish**. The creator becomes the default workspace owner. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1], [[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/faq-security-copilot?utm_source=chatgpt.com)][2])

---

## Step 3: Optional – Enable Plugins/Data Sources

To unlock full functionality (e.g., Intune, Defender XDR, Sentinel), enable plugins:

1. In Security Copilot, click **Sources** in the prompt bar.
2. Toggle desired plugins (e.g., Intune).
3. Ensure you have proper **RBAC permissions** (like Intune Administrator or Security Admin). ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/faq-security-copilot?utm_source=chatgpt.com)][2], [[learn.microsoft.com](https://learn.microsoft.com/en-us/intune/intune-service/copilot/security-copilot?utm_source=chatgpt.com)][3])

---

## Step 4: Kick Off & Best Practices

* **Recommended start**: provision \~3 SCUs + unlimited overage for initial testing. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1])
* Monitor usage via built-in **dashboard** to adjust capacity. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1])
* **Assign roles** to control who can use and configure Copilot. ([[learn.microsoft.com](https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com)][1])

---

### ✅ TL;DR

| Task                            | Who does it?                   | Where it’s done                  |
| ------------------------------- | ------------------------------ | -------------------------------- |
| Set up SCUs                     | Subscription owner/contributor | Security Copilot or Azure portal |
| Create workspace environment    | Same as above                  | Security Copilot portal          |
| Enable data-source plugins      | Security Admin/Intune Admin    | Security Copilot portal          |
| Assign user roles & permissions | Workspace owner/Security Admin | Security Copilot portal          |

---

With SCUs provisioned, a workspace created, and plugins enabled—your Security Copilot will be fully operational. Keep a close eye on your usage dashboard and role assignments to maintain security and cost control.



[1]: https://learn.microsoft.com/en-us/copilot/security/get-started-security-copilot?utm_source=chatgpt.com "Get started with Microsoft Security Copilot"
[2]: https://learn.microsoft.com/en-us/copilot/security/faq-security-copilot?utm_source=chatgpt.com "Microsoft Security Copilot Frequently Asked Questions"
[3]: https://learn.microsoft.com/en-us/intune/intune-service/copilot/security-copilot?utm_source=chatgpt.com "Security Copilot in Microsoft Intune"