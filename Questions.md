1. What's the difference between 'ALL' and 'CLUSTER'?

 * The difference is what is defined in the YAML file. In this example, they are the same, but they can be different. CLUSTER is the default key, so if you omit the key, you will get :CLUSTER, but you must explicitly ask for :ALL.

    ALL:
      - hostname1
      - hostnam2
    CLUSTER:
      - hostname1
      - hostname2
    CONFIG: app-config-version-1.2.3
    CONTAINER: appname
    CONTEXTPATH:

2. how do you query HOSTS and GROUPS?

The basic syntax is:

 * %HOSTS and %GROUPS 
 * %HOSTS:xyz has all the hosts that xyz is responsible for. @xyz is a shortcut for the above. 
 * %GROUPS:abc has all the machines in the group abc and @abc is a shortcut. 
 * %GROUPS:KEYS has all the group names.

also, there are set operations,

 * @xyz,-xyz901001 has all the hosts in xyz group except for xyz901001.
 * @xyz,&@abc has all the hosts both in group xyz and group abc.


3. why do we need librange?

4. Where can I find logs?

* You can see queries in apache access and error logs
* Some logging is in messages/syslog if things are not working (more often the case during setup/install)
* You can attach strace to httpd and follow forks to get more detailed "logging"  and insight into what mod_range and libcrange are doing
  * The following bash function works on RHEL7, should work on prior versions/Fedora too; it logs to /tmp/stracelog:

    strace_http ()
    {
        export pids=$(ps -ef | grep http | grep -v grep  | awk '{print $2}' | while read pid; do echo -ne "-p $pid "; done );
        strace -f $pids 2>&1 | tee /tmp/strace.log
    }
