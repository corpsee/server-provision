Vagrant.configure("2") do |config|
#    config.vm.box      = "bento/ubuntu-24.04" # Ubuntu 24.04 Noble Numba
    config.vm.box      = "cloud-image/ubuntu-26.04" # Ubuntu 26.04 Resolute Racoon
    config.vm.hostname = "corpsee.test"

    config.vm.network :private_network, ip: "192.168.56.10"
    config.ssh.forward_agent = true

    config.vm.provider :virtualbox do |virtualbox|
        virtualbox.name = "webserver"
        virtualbox.customize [
            "modifyvm", :id,
            "--name", "webserver",
            "--memory", "1024",
            "--natdnshostresolver1", "on",
            "--cpus", 1,
        ]
    end

    config.vm.provision "main", type: "ansible" do |main|
        main.playbook           = "playbooks/web_server/main.yml"
        main.inventory_path     = "inventories/vagrant.yml"
        main.compatibility_mode = "2.0"
        main.limit              = 'all'
        main.verbose            = "vvv"
    end

    config.vm.provision "corpsee_blog_init", type: "ansible", run: "never" do |corpsee_blog_init|
        corpsee_blog_init.playbook           = "playbooks/web_server/corpsee_blog_init.yml"
        corpsee_blog_init.inventory_path     = "inventories/vagrant.yml"
        corpsee_blog_init.compatibility_mode = "2.0"
        corpsee_blog_init.limit              = 'all'
        corpsee_blog_init.verbose            = "vvv"
    end

    config.vm.provision "corpsee_site_init", type: "ansible", run: "never" do |corpsee_site_init|
        corpsee_site_init.playbook           = "playbooks/web_server/corpsee_site_init.yml"
        corpsee_site_init.inventory_path     = "inventories/vagrant.yml"
        corpsee_site_init.compatibility_mode = "2.0"
        corpsee_site_init.limit              = 'all'
        corpsee_site_init.verbose            = "vvv"
    end

    config.vm.provision "two_coins_init", type: "ansible", run: "never" do |two_coins_init|
        two_coins_init.playbook           = "playbooks/web_server/two_coins_init.yml"
        two_coins_init.inventory_path     = "inventories/vagrant.yml"
        two_coins_init.compatibility_mode = "2.0"
        two_coins_init.limit              = 'all'
        two_coins_init.verbose            = "vvv"
    end

    config.vm.provision "php_censor_init", type: "ansible", run: "never" do |php_censor_init|
        php_censor_init.playbook           = "playbooks/web_server/php_censor_init.yml"
        php_censor_init.inventory_path     = "inventories/vagrant.yml"
        php_censor_init.compatibility_mode = "2.0"
        php_censor_init.limit              = 'all'
        php_censor_init.verbose            = "vvv"
    end

    config.vm.provision "php_censor_test_init", type: "ansible", run: "never" do |php_censor_test_init|
        php_censor_test_init.playbook           = "playbooks/web_server/php_censor_test_init.yml"
        php_censor_test_init.inventory_path     = "inventories/vagrant.yml"
        php_censor_test_init.compatibility_mode = "2.0"
        php_censor_test_init.limit              = 'all'
        php_censor_test_init.verbose            = "vvv"
    end

    config.vm.provision "php_censor_site_init", type: "ansible", run: "never" do |php_censor_site_init|
        php_censor_site_init.playbook           = "playbooks/web_server/php_censor_site_init.yml"
        php_censor_site_init.inventory_path     = "inventories/vagrant.yml"
        php_censor_site_init.compatibility_mode = "2.0"
        php_censor_site_init.limit              = 'all'
        php_censor_site_init.verbose            = "vvv"
    end

    config.vm.provision "corpsee_blog_release", type: "ansible", run: "never" do |corpsee_blog_release|
        corpsee_blog_release.playbook           = "playbooks/web_server/corpsee_blog_release.yml"
        corpsee_blog_release.inventory_path     = "inventories/vagrant.yml"
        if ENV['RELEASE_VERSION']
            corpsee_blog_release.extra_vars = {
                corpsee_blog_version: ENV['RELEASE_VERSION']
            }
        end
        corpsee_blog_release.compatibility_mode = "2.0"
        corpsee_blog_release.limit              = 'all'
        corpsee_blog_release.verbose            = "vvv"
    end

    config.vm.provision "corpsee_site_release", type: "ansible", run: "never" do |corpsee_site_release|
        corpsee_site_release.playbook           = "playbooks/web_server/corpsee_site_release.yml"
        corpsee_site_release.inventory_path     = "inventories/vagrant.yml"
        if ENV['RELEASE_VERSION']
            corpsee_site_release.extra_vars = {
                corpsee_site_version: ENV['RELEASE_VERSION']
            }
        end
        corpsee_site_release.compatibility_mode = "2.0"
        corpsee_site_release.limit              = 'all'
        corpsee_site_release.verbose            = "vvv"
    end

    config.vm.provision "two_coins_release", type: "ansible", run: "never" do |two_coins_release|
        two_coins_release.playbook           = "playbooks/web_server/two_coins_release.yml"
        two_coins_release.inventory_path     = "inventories/vagrant.yml"
        if ENV['RELEASE_VERSION']
            two_coins_release.extra_vars = {
                two_coins_version: ENV['RELEASE_VERSION']
            }
        end
        two_coins_release.compatibility_mode = "2.0"
        two_coins_release.limit              = 'all'
        two_coins_release.verbose            = "vvv"
    end

    config.vm.provision "php_censor_release", type: "ansible", run: "never" do |php_censor_release|
        php_censor_release.playbook           = "playbooks/web_server/php_censor_release.yml"
        php_censor_release.inventory_path     = "inventories/vagrant.yml"
        if ENV['RELEASE_VERSION']
            php_censor_release.extra_vars = {
                php_censor_version: ENV['RELEASE_VERSION']
            }
        end
        php_censor_release.compatibility_mode = "2.0"
        php_censor_release.limit              = 'all'
        php_censor_release.verbose            = "vvv"
    end

    config.vm.provision "php_censor_test_release", type: "ansible", run: "never" do |php_censor_test_release|
        php_censor_test_release.playbook           = "playbooks/web_server/php_censor_test_release.yml"
        php_censor_test_release.inventory_path     = "inventories/vagrant.yml"
        if ENV['RELEASE_VERSION']
            php_censor_test_release.extra_vars         = {
                php_censor_version: ENV['RELEASE_VERSION']
            }
        end
        php_censor_test_release.compatibility_mode = "2.0"
        php_censor_test_release.limit              = 'all'
        php_censor_test_release.verbose            = "vvv"
    end

    config.vm.synced_folder "./", "/vagrant"
end
