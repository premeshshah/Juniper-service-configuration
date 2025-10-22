The purpose of this script is to generate/verify the configuration with input provided.

The tool used : Yaml for Input , J2 for config template and Ansible playbook to  configure the router.

Validation scenarios

*	PRE-CHECK 

     These are the checks needed even before script will login to the device for configuration. If any one of below will fail, this will not generate the config.
     
a.	Assert 'interfaces' var is defined.

b.	Assert interface, description, and VRF are defined for each interface.

c.	Assert IPv4 entries are valid.

d.	Assert IPv6 entries are valid.

e.	Assert VRRP IPv4/IPv6 are valid.

f.	Assert interface is already not configured(this will be compared against the all configured aggregated interface)


*	POST-CHECK

	These are the checks needed afterscript will configure the device to validate the configuration is implemented. Currently there is no rollback action is programmed.
	
a.	Verify IPv4 present entries are present in locally learned routes.

b.	Verify IPv6 present entries are present in locally learned routes.

c.	Verify IPv4/IPv6 absent entries are absent in locally learned routes.

d.	Verify VRRP IPv4/IPv6 present entries are present in show vrrp.

e.	Verify VRRP IPv4/IPv6 absent entries are absent in show vrrp.



*	DEBUG

	Please use verbosity:1 (-v appended to your script)
	
a.	Print Interface terse output.

b.	Print generated config. (A file is created in logs)

c.	Print diff_ config as returned by router. (A file is created in logs)

d.	Print the output of locally generated routes and show vrrp.

e.	Detailed validation (assert) results.


* How to run

time ansible-playbook otc_playbook.yml


* With DEBUG

time ansible-playbook otc_playbook.yml -v