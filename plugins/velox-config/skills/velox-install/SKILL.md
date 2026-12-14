---
name: velox-install
description: Install Velox EDI on Windows when the user asks to install Velox, set up Velox Manager or deploy a first Velox instance. Prepare a password-free answer file for browser users or run the signed installer and Manager commands on a connected target PC.
---

# Install Velox

Use the [Velox installation guide](https://docs.veloxedi.com/docs/installation/install-velox). Establish which Windows computer the user means. A cloud shell cannot install software on their PC. Use the approved signed VeloxSetup installer supplied for their release. The official Manager release feed is [VeloxEDI/velox-manager-dist](https://github.com/VeloxEDI/velox-manager-dist/releases). If the approved asset is unavailable to the user, ask for their installer or distribution link. The signed Manager release manifest identifies the installer version, size and SHA-256. Verify the matching Windows publisher signature. Never guess a download address or start a downgrade.

Use the release's `installation.questions` for a browser-only session. On a connected PC with a matching Manager, pipe `VeloxManager.exe install describe` through `Out-String` in PowerShell and read its JSON. With no compatible Manager, use the verified Setup asset and the silent arguments from the release descriptor, wait for the process and check the exit code. Resume after a required Windows restart. If the release has no installation descriptor, use its supplied installation guide.

Ask only applicable questions and save a UTF-8 JSON object with the exact field IDs and types. Use an existing activation when available. Otherwise offer registration, login or Free. Keep passwords and account registration details out of chat and the file. Explain which Windows account will run the services. For a browser-only user, return the answer file and direct them to choose **Install** in VeloxSetup on the target PC, use **Select answer file...** on the next page, then choose **Auto Install**. If Setup reports the same Manager version is already installed, give them the installed Manager's `install import --answers` command with their saved file path.

For a connected PC, run `install plan --answers <file>`. Correct reported fields and review the resolved instance, release, databases, service account, services and any client registration with the user. Apply that plan with `install apply --plan-id <planId>`. Manager shows any Windows administrator prompt. On `sign_in_required` or `activation_required`, use `install account --plan-id <planId>` if the user needs to register or log in. Let the user operate the private Velox dialog. For a missing service or SQL credential, `install credentials --plan-id <planId>` opens the private Windows prompt. Reapply the same plan after the reported requirement has been met.

Read JSON stdout and the process exit code. Follow a running deployment with `install status --operation-id <operationId>`. For an incomplete installation use Manager's recorded recovery instructions. Report the installation checkpoint, any client-registration result and remaining action. A cloud-only chat cannot verify the local result independently.
