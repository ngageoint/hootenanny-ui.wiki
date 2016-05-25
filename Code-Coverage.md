UI-Coverage will run all .feature files under .../test-files/ui.  Run it via .../scripts/CoverHootUI.sh


### "Live" Coverage while running a test
1. Create VagrantfileLoc
`Vagrant.configure(2) do |config|`
  `config.vm.network "forwarded_port", guest: 5432, host: 5432`
  `config.vm.network "forwarded_port", guest: 8181, host: 8181`
  `config.vm.network "forwarded_port", guest: 8880, host: 8880`
  `config.vm.provider "virtualbox" do |vb|`
     `vb.memory = 16384`
     `vb.cpus = 8`
  `end`
`end`



1. Manually run following commands (found in scripts/CoverHootUi.sh)
`# move istanbul instrumented hoot-ui javascript code into tomcat webapps`
`sudo -u tomcat6 rm -rf /var/lib/tomcat6/webapps/hootenanny-id/js/hoot`
`sudo -u tomcat6 rm -rf /var/lib/tomcat6/webapps/hootenanny-id/js/id`
`sudo -u tomcat6 HOOT_HOME=$HOOT_HOME cp -R $HOOT_HOME/hoot-ui/istanbul/hoot /var/lib/tomcat6/webapps/hootenanny-id/js/hoot`
`sudo -u tomcat6 HOOT_HOME=$HOOT_HOME cp -R $HOOT_HOME/hoot-ui/istanbul/id /var/lib/tomcat6/webapps/hootenanny-id/js/id`

1. Then in another vagrant ssh terminal, run the next set of lines to start the instanbul middleware
`# start istanbul-middleware`
`cd $HOOT_HOME/test-files/ui/coverage_app`
`node app.js`

1. Then you should be able to cd to test-files/ui and run you individual cucumber test to gauge coverage on the files it's hitting
`xvfb-run --server-args="-screen 0, 1024x768x24" cucumber features/translation_assistant.feature`