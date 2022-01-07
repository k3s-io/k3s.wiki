<div id="main-content" class="wiki-content">
                           
K3s currently has only a single command for managing secrets encryption - the <code>--secrets-encryption</code> flag. If this is turned on, a secrets encryption configuration document is generated using a random <code>aescbckey</code> key; this document is stored in the bootstrap data and shared among server nodes via the kube-apiserver <code>--encryption-provider-config</code> <a class="external-link" href="https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/" rel="nofollow" style="text-decoration: none;color: rgb(0,0,0);">CLI flag</a>. There are no provisions for rotating the key, disabling encryption after enabling it, etc. This feature expansion will allow for rotating the encryption key via a multi-step process in a single and multi node cluster. <a class="external-link" href="https://github.com/k3s-io/k3s/issues/3407" rel="nofollow">Ref: Design Doc</a></span></p><h2 id="SecretsEncryptionKeyRotationTestPlan-Feature">Feature</h2><p>secrets-encryption keys rotation and enable/disable of encryption. The is all controlled via a new sub command<span> </span><code>k3s secrets-encrypt</code>. <a class="external-link" href="https://github.com/k3s-io/k3s/pull/4372" rel="nofollow">Ref: Ticket</a></p><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: text; gutter: false; theme: Confluence" data-theme="Confluence">$ k3s secrets-encrypt --help
NAME:
   k3s secrets-encrypt - Control secrets encryption and keys rotation

USAGE:
   k3s secrets-encrypt command [command options] [arguments...]

COMMANDS:
   status     Print current status of secrets encryption
   enable     Enable secrets encryption
   disable    Disable secrets encryption
   prepare    Prepare for encryption keys rotation
   rotate     Rotate secrets encryption keys
   reencrypt  Reencrypt all data with new encryption key

OPTIONS:
   --help, -h  show help</pre>
</div></div><h4 class="auto-cursor-target" id="SecretsEncryptionKeyRotationTestPlan-Note:Stopping/killingandRestartingtheserviceaftereachcommand,exceptstatus,isrequired.Ifnotperformedthentheclustergoesintobadstate">Note: Stopping/killing and Restarting the service after each command, except status, is required. If not performed then the cluster goes in to bad state</h4><h2 id="SecretsEncryptionKeyRotationTestPlan-TestCases">Test Cases</h2><h3 id="SecretsEncryptionKeyRotationTestPlan-Pre-requisite">Pre-requisite</h3><h4 id="SecretsEncryptionKeyRotationTestPlan-Installk3swith`--secrets-encryption`flag">Install k3s with `--secrets-encryption` flag</h4><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">$ curl -sfL https://get.k3s.io | INSTALL_K3S_COMMIT=&lt;commithash&gt; INSTALL_K3S_EXEC=&quot;server --write-kubeconfig-mode 644 --secrets-encryption&quot; sh -</pre>
</div></div><p class="auto-cursor-target">OR</p><h4 class="auto-cursor-target" id="SecretsEncryptionKeyRotationTestPlan-Installk3susingparameter`INSTALL_K3S_SKIP_START=true`.Starttheservicewith`--secrets-encryption`flag">Install k3s using parameter `<span style="color: rgb(0,0,0);">INSTALL_K3S_SKIP_START=true`. </span>Start the service with `--secrets-encryption` flag</h4><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">$ curl -sfL https://get.k3s.io | INSTALL_K3S_COMMIT=&lt;commithash&gt; INSTALL_K3S_EXEC=&quot;server --write-kubeconfig-mode 644&quot; INSTALL_K3S_SKIP_START=true sh -
$ sudo k3s server secrets-encrypt</pre>
</div></div><h4 id="SecretsEncryptionKeyRotationTestPlan-Addingsecret">Adding secret</h4><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">$ kubectl create secret generic secret1 -n default --from-literal=mykey=mydata
secret/secret1 created
$ kubectl describe secret secret1 -n default
Name:         secret1
Namespace:    default
Labels:       &lt;none&gt;
Annotations:  &lt;none&gt;
Type:  Opaque
Data
====
mykey:  6 bytes</pre>
</div></div><div class="table-wrap"><table class="relative-table wrapped confluenceTable" style="width: 100.0%;"><colgroup><col style="width: 1.76797%;"/><col style="width: 12.8425%;"/><col style="width: 31.0518%;"/><col style="width: 5.78335%;"/><col style="width: 25.6274%;"/><col style="width: 9.10195%;"/><col style="width: 13.8251%;"/></colgroup><tbody><tr><th class="confluenceTh">#</th><th class="confluenceTh">Test Case</th><th colspan="1" class="confluenceTh">Steps</th><th class="confluenceTh">Docs Needed?</th><th class="confluenceTh">Expected Result</th><th class="confluenceTh">Pass/Fail Version</th><th colspan="1" class="confluenceTh">Notes /GH issues</th></tr><tr><td colspan="1" class="confluenceTd">1</td><td colspan="1" class="confluenceTd"><p>secrets-encrypt status</p><p>Print current status of secrets encryption</p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status
$ sudo k3s secrets-encrypt status</pre>
</div></div></div></td><td colspan="1" class="confluenceTd">Yes</td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p class="auto-cursor-target">Should show the status of secrets-encryption</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: start
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey</pre>
</div></div><br/></div></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></div></td><td colspan="1" class="confluenceTd">N/A</td></tr><tr><td class="confluenceTd">2</td><td class="confluenceTd"><p><span class="inline-comment-marker" data-ref="b570b459-42b2-4381-80e2-adabe1fee351">secrets-encrypt enable (Enabled by default)</span></p><p><span class="inline-comment-marker" data-ref="b570b459-42b2-4381-80e2-adabe1fee351">Enable secrets encryption</span></p><p><span class="inline-comment-marker" data-ref="b570b459-42b2-4381-80e2-adabe1fee351">Use flag --force --skip to properly enable</span></p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status
$ sudo k3s secrets-encrypt status
# Enable secrets encryption
$ sudo k3s secrets-encrypt enable
# Check status
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s</pre>
</div></div></div></td><td class="confluenceTd">Yes</td><td class="confluenceTd"><div class="content-wrapper"><p>Console output shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>secrets-encryption enabled</pre>
</div></div><p>Status should show the correct state of secrets-encryption</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: start
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd">N/A</td></tr><tr><td class="confluenceTd">3</td><td class="confluenceTd"><p><span class="inline-comment-marker" data-ref="43ca17b3-f2ff-4112-a4a4-28c0885dcc9b"><span class="inline-comment-marker" data-ref="cca0db7a-6f9f-4678-8200-040a22ae24b0">secrets-encrypt disable</span></span></p><p><span class="inline-comment-marker" data-ref="43ca17b3-f2ff-4112-a4a4-28c0885dcc9b">Disable secrets encryption</span></p><p><span class="inline-comment-marker" data-ref="43ca17b3-f2ff-4112-a4a4-28c0885dcc9b">Use flag --force --skip to properly disable</span></p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status, ensure it is enabled
$ sudo k3s secrets-encrypt status
# Disable secrets encryption
$ sudo k3s secrets-encrypt disable
# Check status
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Deploy another secret and ensure it is not encrypted
$ kubectl create secret generic secret2 -n default --from-literal=mykey=mydata</pre>
</div></div></div></td><td class="confluenceTd">Yes</td><td class="confluenceTd"><div class="content-wrapper"><p>Console output shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>secrets-encryption disabled</pre>
</div></div><p>Status should show the correct state of secrets-encryption</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Disabled
Current Rotation Stage: start
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey</pre>
</div></div><p class="auto-cursor-target">Use ETCDCTL to show secrets being encrypted/not encrypted. Change the below command to point to secret1, which should still show <span style="color: rgb(224,30,90);">k8s:enc:aescbc:v1:</span> and not have the data of the secret, meaning it is encrypted. secret2 will not show that, and <strong>will</strong> show the secret data, meaning it is <strong>not</strong> encrypted</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>sudo ETCDCTL_API=3 etcdctl --cert /var/lib/rancher/k3s/server/tls/etcd/server-client.crt --key /var/lib/rancher/k3s/server/tls/etcd/server-client.key --endpoints https://127.0.0.1:2379 --cacert /var/lib/rancher/k3s/server/tls/etcd/server-ca.crt get /registry/secrets/default/secret2 | hexdump -C</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">4</td><td class="confluenceTd"><p>secrets-encrypt prepare</p><p>Prepare for encryption keys rotation</p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status, ensure its enabled
$ sudo k3s secrets-encrypt status
# Prepare secrets encryption
$ sudo k3s secrets-encrypt prepare
# Check status
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s</pre>
</div></div></div></td><td class="confluenceTd">Yes</td><td class="confluenceTd"><div class="content-wrapper"><p>Console output shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>prepare completed successfully</pre>
</div></div><p>Status should show the correct state of secrets-encryption along with new key</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: prepare
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey
        AES-CBC   aescbckey-2021-12-08T21:34:03Z</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">5</td><td class="confluenceTd"><p>secrets-encrypt rotate</p><p>Rotate secrets encryption keys</p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status, ensure its enabled
$ sudo k3s secrets-encrypt status
# Prepare secrets encryption
$ sudo k3s secrets-encrypt prepare
# Check status, ensure it is in prepare stage
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Rotate secrets encryption
$ sudo k3s secrets-encrypt rotate
# Check status
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s</pre>
</div></div></div></td><td class="confluenceTd">Yes</td><td class="confluenceTd"><div class="content-wrapper"><p>Console output shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>rotate completed successfully</pre>
</div></div><p>Status should show the correct state of secrets-encryption with new key as active</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: rotate
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey-2021-12-08T21:34:03Z
        AES-CBC   aescbckey</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">6</td><td class="confluenceTd"><p>secrets-encrypt reencrypt</p><p>Reencrypt all data with new encryption key</p><p>Use flag -f or --force</p></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Check status, ensure its enabled
$ sudo k3s secrets-encrypt status
# Prepare secrets encryption
$ sudo k3s secrets-encrypt prepare
# Check status, ensure it is in prepare stage
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Rotate secrets encryption
$ sudo k3s secrets-encrypt rotate
# Check status, ensure it is in rotate stage
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Re-encrypt secrets encryption
$ sudo k3s secrets-encrypt reencrypt
# Check status, ensure it is in reencrypt_active stage
$ sudo k3s secrets-encrypt status
# Check status until it is in reencrypt_finished stage
$ sudo k3s secrets-encrypt status
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s</pre>
</div></div></div></td><td class="confluenceTd">Yes</td><td class="confluenceTd"><div class="content-wrapper"><p>Console output shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>reencryption started</pre>
</div></div><p>Status should show the correct state of secrets-encryption with new key as active</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: reencrypt_active
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey-2021-12-08T21:34:03Z
        AES-CBC   aescbckey</pre>
</div></div><p class="auto-cursor-target">Status shows correct state of secrets-encryption with new key as active and old key as removed</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Encryption Status: Enabled
Current Rotation Stage: reencrypt_finished
Server Encryption Hashes: All hashes match
Active  Key Type  Name
------  --------  ----
 *      AES-CBC   aescbckey-2021-12-08T21:34:03Z</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr></tbody></table></div><h3 id="SecretsEncryptionKeyRotationTestPlan-Multi-nodecluster(HA)">Multi-node cluster (HA)</h3><h4 id="SecretsEncryptionKeyRotationTestPlan-Withembeddedetcd">With embedded etcd</h4><div class="table-wrap"><table class="relative-table wrapped confluenceTable" style="width: 89.0771%;"><colgroup><col style="width: 1.98491%;"/><col style="width: 12.5953%;"/><col style="width: 60.3562%;"/><col style="width: 8.52916%;"/><col style="width: 8.26567%;"/><col style="width: 8.26874%;"/></colgroup><tbody><tr><th class="confluenceTh">#</th><th class="confluenceTh">Test Case</th><th class="confluenceTh">Steps</th><th class="confluenceTh">Expected Result</th><th class="confluenceTh">Pass/Fail Version</th><th class="confluenceTh">Notes/GH issue</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">Perform secrets encryption rotation on multi node cluster with<br/>3 servers, 1 agent </td><td class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Start up 3 K3s server
$ k3s server --secrets-encryption
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Select ONE server (S1 going forward) to perform the rotate on (doing any stage on any server is supported)
# Perform secrets-encrypt prepare on S1
$ sudo k3s secrets-encrypt prepare
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Perform secrets-encrypt rotate on S1
$ sudo k3s secrets-encrypt rotate
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Perform secrets-encrypt reencrypt on S1
$ sudo k3s secrets-encrypt reencrypt
# Check status on all the servers
$ sudo k3s secrets-encrypt status 
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status </pre>
</div></div></div></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">2</td><td colspan="1" class="confluenceTd">Ensure all <span style="color: rgb(36,41,47);">server nodes perform reconciliation on restart.</span></td><td colspan="1" class="confluenceTd"><ul><li>Start 3 k3s servers (1 cluster-init, 2 --server)</li><li>On server 2 run<span> </span><code>k3s secrets-encrypt prepare</code></li><li>Check that the status has updated only on server 2<span> </span><code>k3s secrets-encrypt status</code></li><li>Kill all 3 servers</li><li>Restart only servers 2 and 3.</li><li>Check that server 3 now has the same status as server 2<span> </span><code>k3s secrets-encrypt status</code></li></ul></td><td colspan="1" class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd">Detailed steps to be added later</td></tr></tbody></table></div><h4 id="SecretsEncryptionKeyRotationTestPlan-WithexternalDB">With external DB</h4><div class="table-wrap"><table class="relative-table wrapped confluenceTable" style="width: 89.0771%;"><colgroup><col style="width: 1.98491%;"/><col style="width: 12.5953%;"/><col style="width: 60.3562%;"/><col style="width: 8.52916%;"/><col style="width: 8.26567%;"/><col style="width: 8.26874%;"/></colgroup><tbody><tr><th class="confluenceTh">#</th><th class="confluenceTh">Test Case</th><th class="confluenceTh">Steps</th><th class="confluenceTh">Expected Result</th><th class="confluenceTh">Pass/Fail Version</th><th class="confluenceTh">Notes/GH issue</th></tr><tr><td class="confluenceTd">1</td><td class="confluenceTd">Perform secrets encryption rotation on multi node cluster with<br/>3 servers, 1 agent </td><td class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Start up 3 K3s server joined to external DB (Ex: mySQL)
$ k3s server --secrets-encryption --datastore-endpoint &quot;mysql://root:mysql@tcp(&lt;server_ip&gt;:3306)/k3s&quot;
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Select ONE server (S1 going forward) to perform the rotate on (doing any stage on any server is supported)
# Perform secrets-encrypt prepare on S1
$ sudo k3s secrets-encrypt prepare
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Perform secrets-encrypt rotate on S1
$ sudo k3s secrets-encrypt rotate
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status 
# Perform secrets-encrypt reencrypt on S1
$ sudo k3s secrets-encrypt reencrypt
# Check status on all the servers
$ sudo k3s secrets-encrypt status 
# Stop/Kill and Restart k3s service on S1
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Once S1 is back up, restart the other two servers
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s
# Check status on all the servers, ensure all shows the same result
$ sudo k3s secrets-encrypt status </pre>
</div></div></div></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td class="confluenceTd"><br/></td></tr></tbody></table></div><h3 class="auto-cursor-target" id="SecretsEncryptionKeyRotationTestPlan-AdditionalScenarios"><span class="inline-comment-marker" data-ref="7e57c593-3883-42d8-adbc-fb69b0857399">Additional Scenarios</span></h3><div class="table-wrap"><table class="relative-table wrapped confluenceTable" style="width: 91.6472%;"><colgroup><col style="width: 1.92921%;"/><col style="width: 10.5847%;"/><col style="width: 34.5594%;"/><col style="width: 41.2558%;"/><col style="width: 5.03727%;"/><col style="width: 6.63365%;"/></colgroup><tbody><tr><th class="confluenceTh">#</th><th class="confluenceTh">Test Scenarios</th><th class="confluenceTh">Steps</th><th class="confluenceTh">Expected Result</th><th class="confluenceTh">Pass/Fail Version</th><th colspan="1" class="confluenceTh">Notes/GH issues</th></tr><tr><td colspan="1" class="confluenceTd">1</td><td colspan="1" class="confluenceTd">Perform commands without restarting k3s</td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Prepare secrets encryption
$ sudo k3s secrets-encrypt prepare
# Rotate secrets encryption
$ sudo k3s secrets-encrypt rotate
# Re-encrypt secrets encryption
$ sudo k3s secrets-encrypt reencrypt
# Stop/Kill and Restart k3s service
$ sudo systemctl stop k3s &amp;&amp; sudo systemctl restart k3s</pre>
</div></div></div></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p class="auto-cursor-target">The system does not restart and goes in to infinite loop with the error below</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>Dec 08 21:39:09 ip-172-31-41-171 k3s[5579]: E1208 21:39:09.263197    5579 cacher.go:420] cacher (*core.Secret): unexpected ListAndWatch error: failed to list *core.Secret: unable to transform key &quot;/registry/secrets/default/default-token-f6bkz&quot;: no matching key was found for the provided AES transformer; reinitializing...
Dec 08 21:39:09 ip-172-31-41-171 k3s[5579]: E1208 21:39:09.941337    5579 reflector.go:138] k8s.io/client-go/informers/factory.go:134: Failed to watch *v1.Secret: failed to list *v1.Secret: Internal error occurred: unable to transform key &quot;/registry/secrets/default/default-token-f6bkz&quot;: no matching key was found for the provided AES transformer</pre>
</div></div></div></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd">This action breaks the cluster so don't try this! This happens because all the secrets gets<span style="color: rgb(0,0,0);"> locked and the key gets thrown away</span></td></tr><tr><td rowspan="5" class="confluenceTd">2</td><td rowspan="5" class="confluenceTd"><p>Perform same command repeatedly / multiple times</p></td><td class="confluenceTd"><p>On running `sudo k3s secrets-encrypt enable`</p></td><td class="confluenceTd"><p>Console shows `secrets-encryption enabled` without any errors</p></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">On running `sudo k3s secrets-encrypt disable`</td><td colspan="1" class="confluenceTd">Console shows `secrets-encryption enabled` without any errors</td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">On running `sudo k3s secrets-encrypt prepare`</td><td colspan="1" class="confluenceTd">Console shows `FATA[0000] <a class="external-link" href="https://127.0.0.1:6443/v1-k3s/encrypt/config" rel="nofollow">https://127.0.0.1:6443/v1-k3s/encrypt/config</a>: 400 Bad Request error secrets-encrypt-90363: see server logs for more info` after showing `prepare completed successfully` on the first command run</td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">On running `sudo k3s secrets-encrypt rotate`</td><td colspan="1" class="confluenceTd">Console shows `FATA[0000] <a class="external-link" href="https://127.0.0.1:6443/v1-k3s/encrypt/config" rel="nofollow">https://127.0.0.1:6443/v1-k3s/encrypt/config</a>: 400 Bad Request error secrets-encrypt-45155: see server logs for more info` after showing `rotate completed successfully` on the first command run</td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">On running `sudo k3s secrets-encrypt reencrypt`</td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p class="auto-cursor-target">Console shows `reencryption started` with no errors but the system gets stuck with rotation stage as `reencrypt_request` and spits out errors in the log </p><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">Dec 10 18:28:15 ip-172-31-32-180 k3s[2146]: time=&quot;2021-12-10T18:28:15Z&quot; level=error msg=&quot;error syncing 'ip-172-31-32-180': handler reencrypt-controller: invalid hash: 8d0f2a2ad73ce974c4cc39874ebcb3b31d142774aed2c4771e4b4205c94a028f found on node ip-172-31-32-180, requeuing&quot;</pre>
</div></div></div></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">3</td><td class="confluenceTd"><p>Perform each stage on different servers in HA cluster</p></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">4</td><td class="confluenceTd"><p>Perform commands out of sync</p></td><td class="confluenceTd"><div class="content-wrapper"><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre># Rotate secrets encryption
$ sudo k3s secrets-encrypt rotate
# Prepare secrets encryption
$ sudo k3s secrets-encrypt prepare
# Disable secrets encryption
$ sudo k3s secrets-encrypt disable
# Enable secrets encryption
$ sudo k3s secrets-encrypt enable</pre>
</div></div></div></td><td class="confluenceTd"><div class="content-wrapper"><p>Console shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>FATA[0000] https://127.0.0.1:6443/v1-k3s/encrypt/config: 400 Bad Request error secrets-encrypt-5012: see server logs for more info</pre>
</div></div></div></td><td class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">5</td><td class="confluenceTd"><p>Perform re-encrypt with 1000+ secrets stored in the DB</p></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd">6</td><td colspan="1" class="confluenceTd"><span style="color: rgb(39,39,39);text-decoration: none;">Perform commands on agent node instead of server</span></td><td colspan="1" class="confluenceTd"><p>Install k3s with 1 server and 1 agent node<br/>On the agent node, ran</p><pre>sudo k3s secrets-encrypt status</pre></td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p class="auto-cursor-target">Console shows</p><div class="preformatted panel conf-macro output-block" data-hasbody="true" data-macro-name="noformat" style="border-width: 1px;"><div class="preformattedContent panelContent">
<pre>FATA[0000] open /var/lib/rancher/k3s/server/token: no such file or directory</pre>
</div></div></div></td><td colspan="1" class="confluenceTd"><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.21.8+k3s1</strong></span></p><p><span style="color: rgb(51,153,102);"><strong>PASS: v1.22.5+k3s1</strong></span></p></td><td colspan="1" class="confluenceTd"><br/></td></tr></tbody></table></div>

                
        
    
        </div>