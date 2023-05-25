# Secret
By following the [official GitHub documentation](https://docs.github.com/fr/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository), create the following repository secrets :
* ADM_NAME
  * The name you want to give to the Ansible account
* ADM_PWD
  * The Ansible account password
* ADM_SSH_PRIVATE_KEY
  * The content of the Ansible SSH private key file (ie: `/root/.ssh/ansible_rsa`)
* ADM_SSH_PUBLIC_KEY
  * The content of the Ansible SSH public key file (ie: `/root/.ssh/ansible_rsa.pub`)
* GH_TKN_SCECRETS_WRITE
  * A GitHub token generated in [Personal access token page](https://github.com/settings/tokens?type=beta) with the `Read access to metadata` and the `Read and Write access to secrets` repository permissions. Follow the [official GitHub documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) for more information.
* GH_TOKEN_PKR
  * A GitHub Personal Access Token dedicated to Packer build
* MAIL_PASSWORD
  * The password used to authenticate to the smtp server
* MAIL_USERNAME
  * The user used to authenticate to the smtp server
* OVH_APPLICATION_KEY
  * OVH application key (obtained by following the [OVH documentation](https://help.ovhcloud.com/csm/fr-api-getting-started-ovhcloud-api?id=kb_article_view&sysparm_article=KB0042789#utilisation-avancee-coupler-les-api-ovhcloud-avec-une-application))
* OVH_APPLICATION_SECRET
  * OVH application secret (obtained by following the [OVH documentation](https://help.ovhcloud.com/csm/fr-api-getting-started-ovhcloud-api?id=kb_article_view&sysparm_article=KB0042789#utilisation-avancee-coupler-les-api-ovhcloud-avec-une-application))
* OVH_CONSUMER_KEY
  * OVH consumer key (obtained by following the [OVH documentation](https://help.ovhcloud.com/csm/fr-api-getting-started-ovhcloud-api?id=kb_article_view&sysparm_article=KB0042789#utilisation-avancee-coupler-les-api-ovhcloud-avec-une-application))
* OVH_CUSTOM_HOSTNAME
  * The simple host name (without domain)
* OVH_GATEWAY_IP (deprecated)
  * The OVH gateway used by the bare metal server. Can be variabilized ([Find the OVH gateway](https://help.ovhcloud.com/csm/fr-dedicated-servers-network-bridging?id=kb_article_view&sysparm_article=KB0043733)).
* OVH_PROXMOX_SERVER
  * The OVH bare metal server name. Useful if existing other servers. Can be variabilized if only one server.
* OVH_SSH_KEY_NAME
  * The name of the SSH key imported in OVH console to use to deploy to the server
* OVH_SSH_PRIVATE_KEY
  * The content of the root SSH private key file (ie: `/root/.ssh/root_rsa`)
* OVH_SSH_PUBLIC_KEY
  * The content of the root SSH public key file (ie: `/root/.ssh/root_rsa.pub`)
* OVH_VIRTUAL_IP
  * The additional IP to use with Proxmox. Can be variabilized.
* PFSENSE_ADM_PWD
  * The password to use with the pfSense default admin account.
* PFSENSE_ADM_SSH_PRIVATE_KEY
  * The private key to inject to the pfSense default admin account.
* PFSENSE_ADM_SSH_PUBLIC_KEY
  * The public key to use to connect to the pfSense default admin account.
* PFSENSE_SSH_PORT
  * The desired SSH port pfSense is listening to.
* PROXMOX_ADM_NAME
  * The username to use to manage Proxmox
* PROXMOX_ADM_TOKEN_ID
  * The token ID to use to manage Proxmox
* PROXMOX_ADM_TOKEN_SECRET
  * The token secret to use to manage Proxmox
* PROXMOX_FQDN
  * The FQDN associated to the OVH_VIRTUAL_IP. OVH_VIRTUAL_IP can be used directly.
* PROXMOX_URL
  * The complete Proxmox URL. Contains the PROXMOX_FQDN.
* TERRAFORM_CLOUD_ORG
  * The Terraform organization to use
* TERRAFORM_CLOUD_TOKEN
  * The Terraform token to use
* TERRAFORM_CLOUD_WORKSPACE
  * The Terraform workspace to use
* TERRAFORM_USR_NAME
  * The Terraform username to use
* TERRAFORM_USR_TOKEN_ID
  * The Terraform token to use
* TERRAFORM_USR_TOKEN_SECRET
  * The Terraform token secret to use

# Variables
By following the [official GitHub documentation](https://docs.github.com/fr/actions/learn-github-actions/variables#creating-configuration-variables-for-a-repository), create the following repository variables :
* OVH_ENDPOINT
  * The OVH endpoint to use
  * Exemple : `ovh-eu`
* OVH_TEMPLATE
  * The OVH template to create and use
  * Exemple : `proxmox7_64_raid5`
* PFSENSE_ISO_CHECKSUM
  * The pfSense ISO checksum
  * Exemple : `sha256:941a68c7f20c4b635447cceda429a027f816bdb78d54b8252bb87abf1fc22ee3`
* PFSENSE_ISO_FILE
  * The pfSense ISO file base name (without the .gz extension)
  * Exemple : `pfSense-CE-2.6.0-RELEASE-amd64.iso`
* PFSENSE_ISO_URL
  * The pfSense ISO URL to download from
  * Exemple : `https://atxfiles.netgate.com/mirror/downloads/pfSense-CE-2.6.0-RELEASE-amd64.iso.gz`
* ROCKY9_ISO_CHECKSUM
  * The Rocky Linux ISO checksum
  * Exemple : `sha256:bae6eeda84ecdc32eb7113522e3cd619f7c8fc3504cb024707294e3c54e58b40`
* ROCKY9_ISO_URL
  * The Rocky Linux ISO URL to download from
  * Exemple : `https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.1-x86_64-minimal.iso`
