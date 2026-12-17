```yaml
╭ [0] ╭ Target         : nmaguiar/baseutils:latest (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e7780aa227d9e321e9c393760591976d06a55e9eef3675f7d3d5a
│                       │      │                   a16dbcc1ae5 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://busybox.com                                           
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6678b9f123990c63156f1eae802f77b17f3871a4d407ccf5f894b
│                       │      │                   b665580fcf8 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs                  
│                       │      │                  ───────
│                       │      │                  CWE-416
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References                                                                    
│                       │      │                  ─────────────────────────────────────────────────────────────
│                       │      │                  http://busybox.com                                           
│                       │      │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                       │      │                  https://busybox.net                                          
│                       │      │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                       │      │                  html                                                         
│                       │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                       │      │                                                                               
│                       │      │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ec2ca516182f41c1840b6cf55475d4813c6e7f28d04fc2cb8f86f
│                       │      │                   11ac303b825 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111480
│                       │                         https://curl.se/docs/CVE-2026-111480.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111480      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:095e95de2c47590ecc5bde049bb0c280fedb917960f116b29d13f
│                       │      │                   f87fa4de3ff 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111484
│                       │                         https://curl.se/docs/CVE-2026-111484.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111484      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111484      
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e16f1a5217d3e20bcbafa7ef75f9bf21c4b96e71c3ba3d29ba93a
│                       │      │                   9f66af9c5c1 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111878
│                       │                         https://curl.se/docs/CVE-2026-111878.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111878      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:873e1143f60c8ae296a213c2bfd389608fe6f55bdf01d6973e346
│                       │      │                   824036ec8b4 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111952
│                       │                         https://curl.se/docs/CVE-2026-111952.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111952      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:937f492e073e3fdb8a8e77c516fa85dd814be13a5ee7ea7c04be1
│                       │      │                   afc2828c669 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111954
│                       │                         https://curl.se/docs/CVE-2026-111954.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111954      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:04d8dfbe5f2eca0ac9f2275926a2578523ef605bff890bd1990db
│                       │      │                   60537e15e38 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125700
│                       │                         https://curl.se/docs/CVE-2026-125700.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125700      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8ee68c151dbc4fce9ea67120b1ec5a5dd3a3c46eec4bec90ad5a3
│                       │      │                   af929938c93 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111481
│                       │                         https://curl.se/docs/CVE-2026-111481.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111481      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a0a550e3bc503e9b19bed11c98a4ad47ad69a2d776342c98a015b
│                       │      │                   f8eea15cbee 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111950
│                       │                         https://curl.se/docs/CVE-2026-111950.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111950      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:32d043cc2f9af95e5019003d2309d0883edf0132f2d02c4f7e7b9
│                       │      │                   c92dd5233aa 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111951
│                       │                         https://curl.se/docs/CVE-2026-111951.html             
│                       │                         https://github.com/curl/curl-www/pull/660             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111951      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7d838446fabd47c2e0895d4ea237c04fa6d47c2fa1e28cb9f30f5
│                       │      │                   7d63704a398 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124333
│                       │                         https://curl.se/docs/CVE-2026-124333.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124333      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2bac518747f0c4dcf4b22d9bd116d1b142a9977c06e2ab603ddef
│                       │      │                   a32cda4faa1 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124334
│                       │                         https://curl.se/docs/CVE-2026-124334.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124334      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0d6a433b7369b122bae1c6ff6766b4aee935704214d42ecd0821a
│                       │      │                   aefc67f8c4c 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125701
│                       │                         https://curl.se/docs/CVE-2026-125701.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125701      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125701      
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0852d9d8a89e082df10c721ee49057286839daa03e0d17f655448
│                       │      │                   444865d1cf8 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111480
│                       │                         https://curl.se/docs/CVE-2026-111480.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111480      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111480      
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bc28d5eaf6246c73a9428cdec3240a78e2ca4a21d9a405d3ee4c8
│                       │      │                   ecf1bef7d2d 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111484
│                       │                         https://curl.se/docs/CVE-2026-111484.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111484      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111484      
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bbb9525724ef998786e93a7b82dbdb54a615c00712502d7d545f0
│                       │      │                   9d70557a883 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111878
│                       │                         https://curl.se/docs/CVE-2026-111878.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111878      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111878      
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b6f961e84e5514bb86f1d80eac9d522a1995d2dd6f07061084f35
│                       │      │                   fefd6ffe381 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111952
│                       │                         https://curl.se/docs/CVE-2026-111952.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111952      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111952      
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c1afc7bc84401f23b9c993b63b3486f5e96261b122527aaeb2f5b
│                       │      │                   f3bea1cd206 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111954
│                       │                         https://curl.se/docs/CVE-2026-111954.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111954      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111954      
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:45df9311c33193588f8478ceadc899bb96d180d39cf0a34a0271c
│                       │      │                   1eb1ec60687 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125700
│                       │                         https://curl.se/docs/CVE-2026-125700.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125700      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125700      
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:45d9197c6fb810281afb182052964bd140ce84f82b9e844da4df5
│                       │      │                   2688214afc6 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111481
│                       │                         https://curl.se/docs/CVE-2026-111481.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111481      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111481      
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:33d8d8521fe5cba70aa09d1415df92cc0fe9ab4e3db7c82251476
│                       │      │                   a988e06e66a 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111950
│                       │                         https://curl.se/docs/CVE-2026-111950.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111950      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111950      
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:78eebafceee6f3f560922af8ef393bbd8fe8f75b0922d3bf4f5f9
│                       │      │                   9876549becd 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-111951
│                       │                         https://curl.se/docs/CVE-2026-111951.html             
│                       │                         https://github.com/curl/curl-www/pull/660             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-111951      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-111951      
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4fd8c290ef6969cc1c7a29e5465cf0eea1095a6cc628eae3a7845
│                       │      │                   7fcf666d162 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124333
│                       │                         https://curl.se/docs/CVE-2026-124333.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124333      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124333      
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:87cf60639858e7a699402f1f29233bae32298a6ec8c02ac717744
│                       │      │                   a253dba4098 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-124334
│                       │                         https://curl.se/docs/CVE-2026-124334.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-124334      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-124334      
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                       │      │                  │         e1572ae092c7d52586f6 
│                       │      │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                       │      │                            bfbbb4f3e8c391e20852 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:39dbded829d586584434edf7aab92099b1e254405646288f71a64
│                       │      │                   6b13f5b6ffc 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References                                                             
│                       │                         ──────────────────────────────────────────────────────
│                       │                         https://access.redhat.com/security/cve/CVE-2026-125701
│                       │                         https://curl.se/docs/CVE-2026-125701.html             
│                       │                         https://nvd.nist.gov/vuln/detail/CVE-2026-125701      
│                       │                         https://www.cve.org/CVERecord?id=CVE-2026-125701      
│                       ╰ [26] ╭ VulnerabilityID : CVE-2026-38753 
│                              ├ PkgID           : ssl_client@1.38.0-r9 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                              │                  │       o=3.25.0 
│                              │                  ╰ UID : ec82c431ba667847 
│                              ├ InstalledVersion: 1.38.0-r9 
│                              ├ FixedVersion    : 1.38.0-r10 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:4c77fec9e1e730b28a705db486297077ff068bed200f
│                              │                  │         e1572ae092c7d52586f6 
│                              │                  ╰ DiffID: sha256:9a31867c24c76d32554915ab9b7828a125cea2a23ff9
│                              │                            bfbbb4f3e8c391e20852 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:af0c87972985d6d861aeac2b60e397b0ae77327c7b1dba2310916
│                              │                   41a92d01272 
│                              ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                              │                   in awk_sub() function 
│                              ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                              │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                              │                   Service (DoS) via supplying a crafted AWK script. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-416
│                              ├ VendorSeverity   ╭ azure : 2 
│                              │                  ╰ redhat: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                              │                           │           /A:H 
│                              │                           ╰ V3Score : 7.5 
│                              ├ References                                                                    
│                              │                  ─────────────────────────────────────────────────────────────
│                              │                  http://busybox.com                                           
│                              │                  https://access.redhat.com/security/cve/CVE-2026-38753        
│                              │                  https://busybox.net                                          
│                              │                  https://lists.busybox.net/pipermail/busybox/2026-June/092352.
│                              │                  html                                                         
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-38753              
│                              │                                                                               
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-38753              
│                              ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                              ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
