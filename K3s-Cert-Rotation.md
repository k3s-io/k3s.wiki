<h3 id="K3SCertRotation-[designdocCertificateRotation]"><a class="external-link" href="https://github.com/k3s-io/k3s/issues/4271" rel="nofollow">[design doc Certificate Rotation]</a></h3>
<h2 id="K3SCertRotation-Feature">Feature</h2>
<p>Certificate rotation </p>
<div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: text; gutter: false; theme: Confluence" data-theme="Confluence">$ k3s certificate -h
NAME:
   k3s certificate - Certificates management

USAGE:
   k3s certificate command [command options] [arguments...]

COMMANDS:
   rotate  Certificate rotation

OPTIONS:
   --debug                     (logging) Turn on debug logs [$K3S_DEBUG]
   --config FILE, -c FILE      (config) Load configuration from FILE (default: &quot;/etc/rancher/k3s/config.yaml&quot;) [$K3S_CONFIG_FILE]
   --log value, -l value       (logging) Log to file
   --alsologtostderr           (logging) Log to standard error as well as file (if set)
   --data-dir value, -d value  (data) Folder to hold state default /var/lib/rancher/k3s or ${HOME}/.rancher/k3s if not root
   --service value, -s value   List of services to rotate certificates for. Options include (admin, api-server, controller-manager, scheduler, k3s-controller, k3s-server, cloud-controller, etcd, auth-proxy, kubelet, kube-proxy)
   --help, -h                  show help</pre>
</div></div>
<h3 id="K3SCertRotation-TestCases"><br/><br/>Test Cases</h3><div class="table-wrap"><table class="wrapped relative-table confluenceTable" style="width: 75.0%;"><colgroup><col style="width: 2.53491%;"/><col style="width: 8.8052%;"/><col style="width: 9.67328%;"/><col style="width: 10.7616%;"/><col style="width: 15.8405%;"/><col style="width: 9.48243%;"/><col style="width: 5.88246%;"/></colgroup><tbody><tr><th class="confluenceTh"><p><strong></strong></p></th><th class="confluenceTh"><p><strong>(P1) Areas</strong></p></th><th class="confluenceTh"><p><strong>Expected Result</strong></p></th><th class="confluenceTh"><p><strong>Docs Needed?</strong></p></th><th class="confluenceTh"><p><strong>Test Cases</strong></p></th><th class="confluenceTh"><p><strong>Pass or Fail or Warn</strong></p></th><th class="confluenceTh"><p><strong>Notes / GH Issue</strong></p></th></tr><tr><td class="confluenceTd"><p>1</p></td><td class="confluenceTd"><p><em>All certs to be rotated before they expire automatically on startup</em></p></td><td class="confluenceTd"><p>Any certificate that have less or equal 90 days left for its expiration should be successfully rotated along with its key</p></td><td class="confluenceTd"><p>Yes</p><p><a class="external-link" href="https://github.com/k3s-io/k3s/issues/4271" rel="nofollow">https://github.com/k3s-io/k3s/issues/4271</a></p></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>PREREQUISTIES: </strong>You need a custom binary from a developer that generates the certs with less than 90 days expiration date (15 minutes is a good time-frame for testing).</p><p><strong>NOTE: </strong>While testing you may see CA certs - these are currently expected to always be 10 years. </p><p><strong>Test on server:</strong></p><ol><li><p>start k3s server with a custom binary that generates the certs with less than 90 days expiration date</p></li><li><p>Before testing you should make sure the certs are about to expire, you can make sure of that using the following command:</p></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">cd /var/lib/rancher/k3s/server/tls
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done</pre>
</div></div><p>3. stop k3s server and replace the binary with the release that contain cert rotation feature</p><p>4. validate by rerunning the command from step 2, you should see that all certs has been rotated successfully</p><p><br/></p><p><strong>Test on agent:</strong></p><ol><li><p>start k3s server with a custom binary that generates the certs with less than 90 days expiration date</p></li><li><p>Join a k3s agent</p></li><li><p>On agent you should make sure the certs are about to expire, you can make sure of that using the following command:</p></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/agent
for i in `ls *.crt` ; do echo $i; openssl x509 -enddate -noout -in $i; done</pre>
</div></div><p>3. stop k3s server and replace the binary with the release that contain cert rotation feature and rerun the server</p><p>4. restart the agent to pull the new certs</p><p>4. validate by rerunning the command from step 3, you should see that all certs has been rotated successfully</p></div></td><td data-highlight-colour="ffffff" class="confluenceTd"><p><br/></p></td><td class="confluenceTd"><p><br/></p></td></tr><tr><td class="confluenceTd"><p>2</p></td><td class="confluenceTd"><p>Recover from expired certs</p></td><td class="confluenceTd"><p>Make sure that clusters with expired certs will be recovered after restarting k3s server</p></td><td class="confluenceTd"><p><br/></p></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>PREREQUISTIES: </strong>You need a custom binary from a developer that generates the certs with less than 90 days expiration date (10 minutes is a good time-frame).</p><p><strong>NOTE: </strong>While testing you may see CA certs - these are currently expected to always be 10 years. </p><p><strong>Test on server and agent:</strong></p><ol><li><p>start k3s server with a custom binary that generates the certs with 10 min expiration</p></li><li><p>Join a k3s agent</p></li><li><p>wait until the certs are expired and validate that its expired using <code>kubectl get nodes</code> and by checking expiration date on both server and agents certs</p></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> on server
 IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/server/tls
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done
 on agent
 IGNORE any CA cert(s)
cd /var/lib/rancher/k3s/agent
for i in `ls *.crt`; do echo $i; openssl x509 -enddate -noout -in $i; done</pre>
</div></div><p>4. stop k3s server and replace the binary with the release that contain cert rotation feature, also restart k3s agent to allow it to pull the new certs</p><p>5. make sure the server is functional and no longer sending cert expired errors</p></div></td><td class="confluenceTd"><p><br/></p><p><br/></p></td><td class="confluenceTd"><p><br/></p></td></tr><tr><td class="confluenceTd">3</td><td class="confluenceTd">Rotate ALL certs with CLI </td><td class="confluenceTd"><p>expect that existing certs have been backed up adjacent to existing tls certs directory. New certs directory is created with all relevant files.</p><p><br/></p><p><br/></p><p><em>k3s operates normally without expired certificates in the cluster</em></p></td><td class="confluenceTd"><p><span style="color: rgb(0,184,217);"><strong><a class="external-link" href="https://github.com/k3s-io/k3s/issues/4271" rel="nofollow">https://github.com/k3s-io/k3s/issues/4271</a></strong></span></p><p><span style="color: rgb(0,184,217);"><strong>Yes - needs documentation</strong></span></p></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>Test on server:</strong></p><ol><li>start k3s server wait for single node to get to ready state</li><li>stop k3s, verify this by checking the status if necessary</li><li>k3s certificate rotate --debug<br/>This command will back up tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li><li>The following eight files should be duplicated in both directories<strong><br/></strong><span style="color: rgb(0,0,0);">• client-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• client-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• request-header-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• request-header-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• server-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• server-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• service.key are identical</span></li><li><span style="color: rgb(0,0,0);">After verifying certs have rotated restart the server</span></li><li><span style="color: rgb(0,0,0);">verify service health and node comes back up to a ready state</span></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk '{print $2}' | xargs basename -a | awk 'BEGIN{print &quot;Identical Files:  &quot;}; {print $1}' 
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</pre>
</div></div><p><strong><br/></strong></p></div></td><td class="confluenceTd">pass on v1.22.5-rc1+k3s1</td><td class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">4</td><td class="confluenceTd"><p>rotate specific certs with CLI - k3s certificate rotate --service &lt;VALUE&gt;</p><p>admin</p><p>api-server</p><p>controller-manager</p><p>scheduler</p><p>k3s-controller</p><p>k3s-server</p><p>cloud-controller</p><p>etcd</p><p>auth-proxy</p><p>kubelet</p><p>kube-proxy</p></td><td class="confluenceTd">expect that existing targeted cert is backed up adjacent to existing tls directory. New cert is located in the correct location. </td><td class="confluenceTd"><p><span style="color: rgb(0,184,217);"><strong>Yes - needs documentation</strong></span></p></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>Test on server:</strong></p><ol><li>start k3s server wait for single node to get to ready state</li><li>stop k3s, verify this by checking the status if necessary</li><li>k3s certificate rotate --service &lt;VALUE&gt; --debug<br/>This command will back up the related tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li><li><span style="color: rgb(0,0,0);">After verifying certs have rotated restart the server</span></li><li><span style="color: rgb(0,0,0);">verify service health and node comes back up to a ready state</span></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate --service &lt;VALUE&gt; 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk '{print $2}' | xargs basename -a | awk 'BEGIN{print &quot;Identical Files:  &quot;}; {print $1}'

$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</pre>
</div></div><p><strong><br/></strong></p></div></td><td class="confluenceTd">pass on v1.22.5-rc1+k3s1</td><td class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">5</td><td class="confluenceTd">rotate certs with a live workload through the CLI - k3s certificate rotate </td><td class="confluenceTd"><br/></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>PREREQUISTIES: </strong>Deploy workload to a cluster 3 servers 1 agent node</p><p><strong>Test on server:</strong></p><ol><li>start k3s server wait for single node to get to ready state</li><li>stop k3s, verify this by checking the status if necessary</li><li>k3s certificate rotate --debug<br/>This command will back up tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li><li>The following eight files should be duplicated in both directories<strong><br/></strong><span style="color: rgb(0,0,0);">• client-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• client-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• request-header-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• request-header-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• server-ca.crt are identical</span><br/><span style="color: rgb(0,0,0);">• server-ca.key are identical</span><br/><span style="color: rgb(0,0,0);">• service.key are identical</span></li><li><span style="color: rgb(0,0,0);">After verifying certs have rotated restart the server</span></li><li><span style="color: rgb(0,0,0);">verify service health and node comes back up to a ready state</span></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk '{print $2}' | xargs basename -a | awk 'BEGIN{print &quot;Identical Files:  &quot;}; {print $1}'
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</pre>
</div></div></div></td><td class="confluenceTd"><p>pass on </p><p><br/></p><p><br/></p></td><td class="confluenceTd"><br/></td></tr><tr><td class="confluenceTd">6</td><td class="confluenceTd">rotate specific cert with a live workload on the cluster   </td><td class="confluenceTd"><br/></td><td class="confluenceTd"><br/></td><td class="confluenceTd"><div class="content-wrapper"><p><strong>PREREQUISTIES: </strong>Deploy workload to a cluster 3 servers 1 agent node</p><p><strong>Test on server:</strong></p><ol><li>start k3s server wait for single node to get to ready state</li><li>stop k3s, verify this by checking the status if necessary</li><li>k3s certificate rotate --service &lt;VALUE&gt; --debug<br/>This command will back up the related tls certs to an adjacent directory /var/lib/rancher/k3s/server/tls-*</li><li><span style="color: rgb(0,0,0);">After verifying certs have rotated restart the server</span></li><li><span style="color: rgb(0,0,0);">verify service health and node comes back up to a ready state</span></li></ol><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;"><div class="codeContent panelContent pdl">
<pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence"> on server
$ k3s server
$ sudo systemctl stop k3s.service
$ sudo systemctl status k3s.service
$ sudo k3s --debug certificate rotate --service &lt;VALUE&gt; 
$ sudo diff -sr /var/lib/rancher/k3s/server/tls /var/lib/rancher/k3s/server/tls-&lt;GENERATED-DURING-ROTATE&gt;/ | grep -i identical | awk '{print $2}' | xargs basename -a | awk 'BEGIN{print &quot;Identical Files:  &quot;}; {print $1}'
 
$ sudo systemctl start k3s.service
$ sudo systemctl status k3s.service
$ sudo chmod 644 /etc/rancher/k3s/k3s.yaml
$ kubectl get nodes</pre>
</div></div><p><strong><br/></strong></p></div></td><td class="confluenceTd">pass on </td><td class="confluenceTd"><br/></td></tr><tr><td colspan="1" class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><p>Functionality to be added</p><h3 id="K3SCertRotation-[designdocCertificateRotation].1"><a class="external-link" href="https://github.com/k3s-io/k3s/issues/4271issue-1032771141" rel="nofollow">[design doc Certificate Rotation]</a></h3><pre>k3s certificate generate-csr
k3s certificate extend-expiry kube-scheduler
k3s certificate extend-expiry --all</pre></td><td colspan="1" class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><p>Additional cases to be aware of malformed individual service certificate rotation still triggered the certs to rotate. </p><p>k3s certificate rotate --service --help</p></td><td colspan="1" class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><br/></td><td colspan="1" class="confluenceTd"><br/></td></tr></tbody></table></div><p><br/></p><p><br/></p></div>