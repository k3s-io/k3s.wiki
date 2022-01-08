### <a href="https://github.com/k3s-io/k3s/issues/4271" class="external-link">[design doc Certificate Rotation]</a>

## Feature

Certificate rotation

```
$ k3s certificate -h
NAME:
   k3s certificate - Certificates management

USAGE:
   k3s certificate command [command options] [arguments...]

COMMANDS:
   rotate  Certificate rotation

OPTIONS:
   --debug                     (logging) Turn on debug logs [$K3S_DEBUG]
   --config FILE, -c FILE      (config) Load configuration from FILE (default: "/etc/rancher/k3s/config.yaml") [$K3S_CONFIG_FILE]
   --log value, -l value       (logging) Log to file
   --alsologtostderr           (logging) Log to standard error as well as file (if set)
   --data-dir value, -d value  (data) Folder to hold state default /var/lib/rancher/k3s or ${HOME}/.rancher/k3s if not root
   --service value, -s value   List of services to rotate certificates for. Options include (admin, api-server, controller-manager, scheduler, k3s-controller, k3s-server, cloud-controller, etcd, auth-proxy, kubelet, kube-proxy)
   --help, -h                  show help
```

###   Test Cases

<div class="table-wrap">

<table>
<colgroup>
<col />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="header">
<th class="Th"></th>
<th class="Th">(P1) Areas</th>
<th class="Th">Expected Result</th>
<th class="Th">Docs Needed?</th>
<th class="Th">Test Cases</th>
<th class="Th">Pass or Fail or Warn</th>
<th class="Th">Notes / GH Issue</th>
</tr>

<tr class="odd">
<td class="Td">1</td>
<td class="Td"><em>All certs to be rotated before they expire automatically on startup</em></td>
<td class="Td">Any certificate that have less or equal 90 days left for its expiration should be successfully rotated along with its key</td>
<td class="Td">Yes
<a href="https://github.com/k3s-io/k3s/issues/4271" class="external-link">https://github.com/k3s-io/k3s/issues/4271</a></td>
<td class="Td"><div class="content-wrapper">
PREREQUISTIES: You need a custom binary from a developer that generates the certs with less than 90 days expiration date (15 minutes is a good time-frame for testing).
NOTE: While testing you may see CA certs - these are currently expected to always be 10 years.
Test on server:
<ol>
<li>start k3s server with a custom binary that generates the certs with less than 90 days expiration date</li>
<li>Before testing you should make sure the certs are about to expire, you can make sure of that using the following command:</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code>cd /var/lib/rancher/k3s/server/tls
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done</code></pre>
</div>
</div>
3. stop k3s server and replace the binary with the release that contain cert rotation feature
4. validate by rerunning the command from step 2, you should see that all certs has been rotated successfully
<br />

Test on agent:
<ol>
<li>start k3s server with a custom binary that generates the certs with less than 90 days expiration date</li>
<li>Join a k3s agent</li>
<li>On agent you should make sure the certs are about to expire, you can make sure of that using the following command:</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/agent
for i in `ls *.crt` ; do echo $i; openssl x509 -enddate -noout -in $i; done</code></pre>
</div>
</div>
3. stop k3s server and replace the binary with the release that contain cert rotation feature and rerun the server
4. restart the agent to pull the new certs
4. validate by rerunning the command from step 3, you should see that all certs has been rotated successfully
</div></td>
<td class="Td" data-highlight-colour="ffffff"><br />
</td>
<td class="Td"><br />
</td>
</tr>
<tr class="even">
<td class="Td">2</td>
<td class="Td">Recover from expired certs</td>
<td class="Td">Make sure that clusters with expired certs will be recovered after restarting k3s server</td>
<td class="Td"><br />
</td>
<td class="Td"><div class="content-wrapper">
PREREQUISTIES: You need a custom binary from a developer that generates the certs with less than 90 days expiration date (10 minutes is a good time-frame).
NOTE: While testing you may see CA certs - these are currently expected to always be 10 years.
Test on server and agent:
<ol>
<li>start k3s server with a custom binary that generates the certs with 10 min expiration</li>
<li>Join a k3s agent</li>
<li>wait until the certs are expired and validate that its expired using <code>kubectl get nodes</code> and by checking expiration date on both server and agents certs</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> on server
 IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/server/tls
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done
 on agent
 IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/agent
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done</code></pre>
</div>
</div>
4. stop k3s server and replace the binary with the release that contain cert rotation feature, also restart k3s agent to allow it to pull the new certs
5. make sure the server is functional and no longer sending cert expired errors
</div></td>
<td class="Td"><br />

<br />
</td>
<td class="Td"><br />
</td>
</tr>
<tr class="odd">
<td class="Td">3</td>
<td class="Td">Rotate ALL certs with CLI</td>
<td class="Td">expect that existing certs have been backed up adjacent to existing tls certs directory. New certs directory is created with all relevant files.
<br />

<br />

<em>k3s operates normally without expired certificates in the cluster</em></td>
<td class="Td"><span style="color: rgb(0,184,217);"><a href="https://github.com/k3s-io/k3s/issues/4271" class="external-link">https://github.com/k3s-io/k3s/issues/4271</a>
<span style="color: rgb(0,184,217);">Yes - needs documentation</td>
<td class="Td"><div class="content-wrapper">
Test on server:
<ol>
<li>start k3s server wait for single node to get to ready state</li>
<li>stop k3s, verify this by checking the status if necessary</li>
<li>k3s certificate rotate --debug<br />
This command will back up tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li>
<li>The following eight files should be duplicated in both directories<br />
• client-ca.crt are identical<br />
• client-ca.key are identical<br />
• request-header-ca.crt are identical<br />
• request-header-ca.key are identical<br />
• server-ca.crt are identical<br />
• server-ca.key are identical<br />
• service.key are identical</li>
<li>After verifying certs have rotated restart the server</li>
<li>verify service health and node comes back up to a ready state</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk &#39;{print $2}&#39; | xargs basename -a | awk &#39;BEGIN{print &quot;Identical Files:  &quot;}; {print $1}&#39; 
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</code></pre>
</div>
</div>
<br />

</div></td>
<td class="Td">pass on v1.22.5-rc1+k3s1</td>
<td class="Td"><br />
</td>
</tr>
<tr class="even">
<td class="Td">4</td>
<td class="Td">rotate specific certs with CLI - k3s certificate rotate --service &lt;VALUE&gt;
admin
api-server
controller-manager
scheduler
k3s-controller
k3s-server
cloud-controller
etcd
auth-proxy
kubelet
kube-proxy</td>
<td class="Td">expect that existing targeted cert is backed up adjacent to existing tls directory. New cert is located in the correct location.</td>
<td class="Td"><span style="color: rgb(0,184,217);">Yes - needs documentation</td>
<td class="Td"><div class="content-wrapper">
Test on server:
<ol>
<li>start k3s server wait for single node to get to ready state</li>
<li>stop k3s, verify this by checking the status if necessary</li>
<li>k3s certificate rotate --service &lt;VALUE&gt; --debug<br />
This command will back up the related tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li>
<li>After verifying certs have rotated restart the server</li>
<li>verify service health and node comes back up to a ready state</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate --service &lt;VALUE&gt; 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk &#39;{print $2}&#39; | xargs basename -a | awk &#39;BEGIN{print &quot;Identical Files:  &quot;}; {print $1}&#39;

$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</code></pre>
</div>
</div>
<br />

</div></td>
<td class="Td">pass on v1.22.5-rc1+k3s1</td>
<td class="Td"><br />
</td>
</tr>
<tr class="odd">
<td class="Td">5</td>
<td class="Td">rotate certs with a live workload through the CLI - k3s certificate rotate</td>
<td class="Td"><br />
</td>
<td class="Td"><br />
</td>
<td class="Td"><div class="content-wrapper">
 Deploy workload to a cluster 3 servers 1 agent node
Test on server:
<ol>
<li>start k3s server wait for single node to get to ready state</li>
<li>stop k3s, verify this by checking the status if necessary</li>
<li>k3s certificate rotate --debug<br />
This command will back up tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li>
<li>The following eight files should be duplicated in both directories<br />
• client-ca.crt are identical<br />
• client-ca.key are identical<br />
• request-header-ca.crt are identical<br />
• request-header-ca.key are identical<br />
• server-ca.crt are identical<br />
• server-ca.key are identical<br />
• service.key are identical</li>
<li>After verifying certs have rotated restart the server</li>
<li>verify service health and node comes back up to a ready state</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk &#39;{print $2}&#39; | xargs basename -a | awk &#39;BEGIN{print &quot;Identical Files:  &quot;}; {print $1}&#39;
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</code></pre>
</div>
</div>
</div></td>
<td class="Td">pass on
<br />
<br />
</td>
<td class="Td"><br />
</td>
</tr>
<tr class="even">
<td class="Td">6</td>
<td class="Td">rotate specific cert with a live workload on the cluster</td>
<td class="Td"><br />
</td>
<td class="Td"><br />
</td>
<td class="Td"><div class="content-wrapper">
PREREQUISTIES: Deploy workload to a cluster 3 servers 1 agent node
Test on server:
<ol>
<li>start k3s server wait for single node to get to ready state</li>
<li>stop k3s, verify this by checking the status if necessary</li>
<li>k3s certificate rotate --service &lt;VALUE&gt; --debug<br />
This command will back up the related tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li>
<li>After verifying certs have rotated restart the server</li>
<li>verify service health and node comes back up to a ready state</li>
</ol>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: " data-theme=""><code> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate --service &lt;VALUE&gt; 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk &#39;{print $2}&#39; | xargs basename -a | awk &#39;BEGIN{print &quot;Identical Files:  &quot;}; {print $1}&#39;
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</code></pre>
</div>
</div>
<br />

</div></td>
<td class="Td">pass on</td>
<td class="Td"><br />
</td>
</tr>
<tr class="odd">
<td class="Td"><br />
</td>
<td class="Td">Functionality to be added
<h3 id="K3SCertRotation-[designdocCertificateRotation].1"><a href="https://github.com/k3s-io/k3s/issues/4271" class="external-link">[design doc Certificate Rotation]</a></h3>
<pre><code>k3s certificate generate-csr
k3s certificate extend-expiry kube-scheduler
k3s certificate extend-expiry --all</code></pre></td>
<td class="Td"><br />
</td>
<td class="Td">Additional cases to be aware of malformed individual service certificate rotation still triggered the certs to rotate.
k3s certificate rotate --service --help</td>
<td class="Td"><br />
</td>
<td class="Td"><br />
</td>
<td class="Td"><br />
</td>
</tr>
</tbody>
</table>
</div>

  

  
