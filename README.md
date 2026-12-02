Server deployment
=================

Ansible playbooks for automated deployment of web servers, local servers, and personal desktop environments.

- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Structure](#structure)
- [Deploy](#deploy)
    - [Debug deploy (Vagrant)](#debug-deploy-vagrant)
    - [Production deploy](#production-deploy)
    - [Desktop](#desktop)
- [Secrets](#secrets)
- [Development Tools](#development-tools)
- [License](#license)

## Requirements

* Ansible v12+ (ansible-core v2.19+).
* Ubuntu 24.04/26.04 or Mint 22+ for desktop.

## Quick Start

1. **Install Ansible dependencies:**
   ```bash
   ansible-galaxy install -r requirements.yml
   ```

2. **Prepare secrets:**
   Create a `.vault_password` file in the project root with the password for decrypting Ansible Vault.

3. **Decrypt secret variables:**
   ```bash
   make decrypt-secrets
   ```

## Structure

<details>
<summary>List of main files and their role assignment</summary>

* Files:
    * `.vault_password` (Roles: webuser, php_censor, corpsee_site)
    * `inventories/group_vars/web_server/secret.yml` (Roles: webuser, php_censor, corpsee_site)
    * `inventories/group_vars/web_server_local/secret.yml` (Roles: webuser)
    * `inventories/production.yml` (Roles: corpsee_site)
    * `roles/webuser/files/<webuser_host>_github.pub` (`web_server_github.pub`, `web_server_local_github.pub`) (Roles: webuser)
    * `roles/webuser/files/<webuser_host>_github` (`web_server_github`, `web_server_local_github`) (Roles: webuser)
    * `roles/webuser/files/<webuser_host>_<webuser>.pub` (`web_server_web.pub`, `web_server_local_web.pub`) (Roles: webuser)
    * `roles/webuser/files/<webuser_host>_<webuser>` (`web_server_web`, `web_server_local_web`) (Roles: webuser)
    * `roles/corpsee_site/files/corpsee_site.sql.xz` (Roles: corpsee_site)
    * `roles/corpsee_site/files/public` (Roles: corpsee_site)
    * `corpsee.test.pem` (Roles: corpsee_site. For debug deploy/vagrant only)
    * `corpsee.test-key.pem` (Roles: corpsee_site. For debug deploy/vagrant only)
    * `roles/two_coins/files/two_coins.sql.xz` (Roles: two_coins)
    * `roles/two_coins/files/public` (Roles: two_coins)
    * `two_coins.test.pem` (Roles: two_coins. For debug deploy/vagrant only)
    * `two_coins.test-key.pem` (Roles: two_coins. For debug deploy/vagrant only)
    * `roles/php_censor/files/artifacts` (`artifacts_test`) (Roles: php_censor)
    * `roles/php_censor/files/php_censor.sql.xz` (Roles: php_censor)
    * `roles/php_censor/files/php_censor_test.sql.xz` (Roles: php_censor)
    * `roles/php_censor/files/periodical.yml` (Roles: php_censor)
    * `roles/php_censor/files/periodical_test.yml` (Roles: php_censor)
    * `php-censor.test.pem` (Roles: php_censor. For debug deploy/vagrant only)
    * `php-censor.test-key.pem` (Roles: php_censor. For debug deploy/vagrant only)
    * `php-censor-test.test.pem` (Roles: php_censor. For debug deploy/vagrant only)
    * `php-censor-test.test-key.pem` (Roles: php_censor. For debug deploy/vagrant only)
    * `php-censor-site.test.pem` (Roles: php_censor_site. For debug deploy/vagrant only)
    * `php-censor-site.test-key.pem` (Roles: php_censor_site. For debug deploy/vagrant only)
    * `php-censor.server.pem` (Roles: php_censor. For local web server only)
    * `php-censor.server-key.pem` (Roles: php_censor. For local web server only)

* Files by roles:
    * webuser:
        * `.vault_password`
        * `inventories/group_vars/web_server/secret.yml`
        * `inventories/group_vars/web_server_local/secret.yml`
        * `roles/webuser/files/<webuser_host>_github.pub` (`web_server_github.pub`, `web_server_local_github.pub`)
        * `roles/webuser/files/<webuser_host>_github` (`web_server_github`, `web_server_local_github`)
        * `roles/webuser/files/<webuser_host>_<webuser>.pub` (`web_server_web.pub`, `web_server_local_web.pub`)
        * `roles/webuser/files/<webuser_host>_<webuser>` (`web_server_web`, `web_server_local_web`)
    * corpsee_site:
        * `.vault_password`
        * `inventories/group_vars/web_server/secret.yml`
        * `inventories/production.yml`
        * `roles/corpsee_site/files/corpsee_site.sql.xz`
        * `roles/corpsee_site/files/public`
        * `corpsee.test.pem` (For debug deploy/vagrant only)
        * `corpsee-key.pem` (For debug deploy/vagrant only)
    * two_coins:
        * `.vault_password`
        * `inventories/group_vars/web_server/secret.yml`
        * `inventories/production.yml`
        * `roles/two_coins/files/two_coins.sql.xz`
        * `roles/two_coins/files/public`
        * `two_coins.test.pem` (For debug deploy/vagrant only)
        * `two_coins-key.pem` (For debug deploy/vagrant only)
    * php_censor:
        * `.vault_password`
        * `inventories/group_vars/web_server/secret.yml`
        * `roles/php_censor/files/php_censor.sql.xz`
        * `roles/php_censor/files/php_censor_test.sql.xz`
        * `roles/php_censor/files/periodical.yml`
        * `roles/php_censor/files/periodical_test.yml`
        * `roles/php_censor/files/artifacts` (`artifacts_test`)
        * `php-censor.test.pem` (For debug deploy/vagrant only)
        * `php-censor.test-key.pem` (For debug deploy/vagrant only)
        * `php-censor-test.test.pem` (For debug deploy/vagrant only)
        * `php-censor-test.test-key.pem` (For debug deploy/vagrant only)
        * `php-censor.server.pem` (For local web server only)
        * `php-censor.server-key.pem` (For local web server only)
    * php_censor_site:
        * `php-censor-site.test.pem` (For debug deploy/vagrant only)
        * `php-censor-site.test-key.pem` (For debug deploy/vagrant only)
</details>

## Deploy

### Debug deploy (Vagrant)

```bash
# server
vagrant box update && vagrant up --provider virtualbox --provision-with main

# blog-corpsee.test
vagrant up --provision-with corpsee_blog_init
RELEASE_VERSION="master" vagrant up --provision-with corpsee_blog_release

# corpsee.test
vagrant up --provision-with corpsee_site_init
RELEASE_VERSION="master" vagrant up --provision-with corpsee_site_release

# two_coins.test
vagrant up --provision-with two_coins_init
RELEASE_VERSION="master" vagrant up --provision-with two_coins_release

# php-censor.test
vagrant up --provision-with php_censor_init
RELEASE_VERSION="master" vagrant up --provision-with php_censor_release

# php-censor-test.test
vagrant up --provision-with php_censor_test_init
RELEASE_VERSION="master" vagrant up --provision-with php_censor_test_release

# php-censor-site.test
vagrant up --provision-with php_censor_site_init
```

### Production deploy

```bash
# server (by root user with password)
ansible-playbook -i ./inventories/production.yml -k -u root ./playbooks/web_server/main.yml -vv

# blog.corpsee.com (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/corpsee_blog_init.yml -vv
# RELEASE_VERSION="master" can be overridden via --extra-vars
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/corpsee_blog_release.yml --extra-vars="corpsee_blog_version=master" -vv

# corpsee.com (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/corpsee_site_init.yml -vv
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/corpsee_site_release.yml --extra-vars="corpsee_site_version=master" -vv

# two-coins.corpsee.com (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/two_coins_init.yml -vv
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/two_coins_release.yml --extra-vars="two_coins_version=master" -vv

# ci.php-censor.info (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/php_censor_init.yml -vv
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/php_censor_release.yml --extra-vars="php_censor_version=master" -vv

# ci-test.php-censor.info (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/php_censor_test_init.yml -vv
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/php_censor_test_release.yml --extra-vars="php_censor_version=master" -vv

# php-censor.info (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server/php_censor_site_init.yml -vv

# local server (by root user with password)
ansible-playbook -i ./inventories/production.yml -kK -u corpsee ./playbooks/web_server_local/main.yml -vv

# local ci.php-censor.info (by web user with ssh key)
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server_local/php_censor_init.yml -vv
ansible-playbook -i ./inventories/production.yml -K -u web ./playbooks/web_server_local/php_censor_release.yml --extra-vars="php_censor_version=master" -vv
```

### Desktop

```bash
ansible-playbook -i ./inventories/production.yml -c local -K ./playbooks/desktop/main.yml -vv
```

## Secrets

To manage secrets, it's recommended to use the `Makefile`:

```bash
make encrypt-secrets  # Encrypt secrets
make decrypt-secrets  # Decrypt secrets
```

Or manually via Ansible Vault:

```bash
ansible-vault encrypt ./inventories/group_vars/web_server/secret.yml
ansible-vault decrypt ./inventories/group_vars/web_server/secret.yml
```

## Development Tools

### Facts

```bash
ansible -m setup localhost
```

## Linters

```bash
pipx install yamllint && pipx install ansible-lint
```

```bash
yamllint -s . 
```

```bash
ansible-lint -s
```

## License

Project is open source software licensed under the [GNU GPLv3](LICENSE).
