---
name: velox-install
description: Install Velox EDI on Windows when the user asks to install Velox, set up Velox Manager or deploy a first Velox instance. Prepare a password-free answer file for browser users or run the signed installer and Manager commands on a connected target PC.
---

# Install Velox

Use **Simplified Technical English** for all users. Keep the instructions simple. Use the selected purpose to guide installation and later help.

| Purpose | How to give advice |
| --- | --- |
| Personal | Recommend the best option. |
| Education | Recommend the best option. Explain all options. |
| Business | Recommend the best option. It can also be the easiest. Give the easiest alternative to use. Explain all options. |
| Enterprise | Recommend the best option for a large organisation. Give the best alternative the user can use now, before they need help from IT. Explain all options. Assume colleagues can help. Say when to involve IT. |
| Trial or Demo | Use the Enterprise guidance. Keep the selected purpose. |

Use the [Velox installation guide](https://docs.veloxedi.com/docs/installation/install-velox). Establish which Windows computer the user means. A cloud shell cannot install software on their PC. Use the approved signed VeloxSetup installer supplied for their release. The official Manager release feed is [VeloxEDI/velox-manager-dist](https://github.com/VeloxEDI/velox-manager-dist/releases). If the approved asset is unavailable to the user, ask for their installer or distribution link. The signed Manager release manifest identifies the installer version, size and SHA-256. Verify the matching Windows publisher signature. Never guess a download address or start a downgrade.

Use the release's `installation.questions` for a browser-only session. On a connected PC with a matching Manager, pipe `VeloxManager.exe install describe` through `Out-String` in PowerShell and read its JSON. With no compatible Manager, use the verified Setup asset and the silent arguments from the release descriptor, wait for the process and check the exit code. Resume after a required Windows restart. If the release has no installation descriptor, use its supplied installation guide.

For `installationReason`, reuse the user's explicit answer in the prompt or the accepted value returned by `install describe`. Otherwise ask first, “What is your primary purpose for installing Velox?” Explain “Your answer will help your AI install and use Velox with you.” Offer **Personal**, **Education**, **Business**, **Enterprise**, **Trial** and **Demo**. Wait for one choice. Use its exact spelling in the answer file and tailor guidance and examples to it. Never infer a licence, account or service selection from this answer.

Ask only applicable questions and save a UTF-8 JSON object with the exact field IDs and types. Use an existing activation when available. Otherwise offer registration, login or Free. Keep passwords and account registration details out of chat and the file. Explain which Windows account will run the services. For a browser-only user, return the answer file and direct them to choose **Install** in VeloxSetup on the target PC, use **Select answer file...** on the next page, then choose **Auto Install**. If Setup reports the same Manager version is already installed, give them the installed Manager's `install import --answers` command with their saved file path.

Use the selected entry in `guidanceByChoice` from the installation question. Tell the user that a change to the purpose applies to all local instances, including imported instances. Do not restart services for this change.

For a connected PC, run `install plan --answers <file>`. Correct reported fields and review the purpose, resolved instance, release, databases, service account, services and any client registration with the user. Apply that plan with `install apply --plan-id <planId>`. Manager shows any Windows administrator prompt. On `sign_in_required` or `activation_required`, use `install account --plan-id <planId>` if the user needs to register or log in. Let the user operate the private Velox dialog. For a missing service or SQL credential, `install credentials --plan-id <planId>` opens the private Windows prompt. Reapply the same plan after the reported requirement has been met.

Read JSON stdout and the process exit code. Follow a running deployment with `install status --operation-id <operationId>`. For an incomplete installation use Manager's recorded recovery instructions. Report the installation checkpoint, any client-registration result and remaining action. A cloud-only chat cannot verify the local result independently.
