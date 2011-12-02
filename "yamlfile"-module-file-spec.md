The "yamlfile" module included with libcrange allows you to specify clusters using a directory full of yaml files.  To use this module, put "loadmodule yamlfile" in /etc/range.conf.

By default, it looks in /etc/range/*.yaml for these files.  Each cluster is represented by one file named CLUSTER.yaml, where CLUSTER is the name of the cluster you want.
Example:

<pre>
$ cat /etc/range/test.yaml
CLUSTER: host1..100.test.com
APPS: 
  - frontend
  - backend
  - mysql
</pre>

This will give you a cluster called "test" with two keys, CLUSTER and APPS.  To access these keys:

<pre>
$ eh %test:CLUSTER
host1..100.test.com

$ eh %test:APPS
frontend,backend,mysql
</pre>

CLUSTER is a default key - if you don't ask for any :KEY at all, you'll get it.

<pre>
$ eh %test
host1..100.test.com
</pre>

You can additionally list the keys that are defined with :KEYS.  This is the only magically defined key.

<pre>
$ eh %test:KEYS
CLUSTER
APPS
</pre>

You can additionally do reverse-lookups on these keys.

<pre>
$ eh 'has(APPS;mysql)'
test
</pre>