```yaml
╭ [0] ╭ Target         : nmaguiar/baseutils:latest (alpine 3.25.0_alpha20260805) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox@1.38.0-r8 
│                       │     ├ PkgName         : busybox 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r8?arch=x86_64&distro=3.
│                       │     │                  │       25.0_alpha20260805 
│                       │     │                  ╰ UID : 438ce47162e32041 
│                       │     ├ InstalledVersion: 1.38.0-r8 
│                       │     ├ FixedVersion    : 1.38.0-r9 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:4e091c0f487eb71c5ba892e722c6973d3f4af7a5011061bfa63239
│                       │     │                   986ca084f6 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox-binsh@1.38.0-r8 
│                       │     ├ PkgName         : busybox-binsh 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r8?arch=x86_64&dis
│                       │     │                  │       tro=3.25.0_alpha20260805 
│                       │     │                  ╰ UID : 395a14750067ba00 
│                       │     ├ InstalledVersion: 1.38.0-r8 
│                       │     ├ FixedVersion    : 1.38.0-r9 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:989c315d667a9771a987e0947d97082cf51a5832cd1517841c8343
│                       │     │                   fbe3e6dc90 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.25.0_alpha20260805 
│                       │     │                  ╰ UID : 51cd4ada20505d7a 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:667cab58bb4800d777d921e88a6976ea327832bc05e2ec1b60cbeb
│                       │     │                   772e66b6f6 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-401
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-124709        
│                       │     │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb13
│                       │     │                  bfbd572a33dbdbf290d2                                          
│                       │     │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6d
│                       │     │                  86c7e862d71ad59c52c7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/f3acb0a3328046741479
│                       │     │                  482c51cec815839e1b05                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-124709              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [3] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.25.0_alpha20260805 
│                       │     │                  ╰ UID : 51cd4ada20505d7a 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:3196ea4a8437953b6a5db957a8401a2f221c4ede412b0a65ab7f67
│                       │     │                   500323b714 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-416
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-107493        
│                       │     │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808f
│                       │     │                  59d35a8d79e541c4e7d7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b549
│                       │     │                  4a6870922b7c6cdd7dd8                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf83
│                       │     │                  334e4a2ec9daf5943a3d                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-107493              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [4] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       5.0_alpha20260805 
│                       │     │                  ╰ UID : ee21e776a3eadbef 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:d5ff699b2bd6039936775c46755e49bfc5d425faa1422acdae57aa
│                       │     │                   35b0c38e4e 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-401
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-124709        
│                       │     │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb13
│                       │     │                  bfbd572a33dbdbf290d2                                          
│                       │     │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6d
│                       │     │                  86c7e862d71ad59c52c7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/f3acb0a3328046741479
│                       │     │                  482c51cec815839e1b05                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-124709              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [5] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       5.0_alpha20260805 
│                       │     │                  ╰ UID : ee21e776a3eadbef 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:8fb299baa0b30fa99dc8fea2dfe8316c0852659e6cf7f512e7ced3
│                       │     │                   de15d60e0f 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-416
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-107493        
│                       │     │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808f
│                       │     │                  59d35a8d79e541c4e7d7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b549
│                       │     │                  4a6870922b7c6cdd7dd8                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf83
│                       │     │                  334e4a2ec9daf5943a3d                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-107493              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [6] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       5.0_alpha20260805 
│                       │     │                  ╰ UID : 380da1055ddae2eb 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:17a856634c21f7ff1dc786448c34c5fae365e0a566a0cbfe235d42
│                       │     │                   375d7286bf 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-401
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-124709        
│                       │     │                  https://github.com/openssl/openssl/commit/22291a6af12f158fbb13
│                       │     │                  bfbd572a33dbdbf290d2                                          
│                       │     │                  https://github.com/openssl/openssl/commit/ead311df1037e7994a6d
│                       │     │                  86c7e862d71ad59c52c7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/f3acb0a3328046741479
│                       │     │                  482c51cec815839e1b05                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-124709              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-124709              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [7] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       5.0_alpha20260805 
│                       │     │                  ╰ UID : 380da1055ddae2eb 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                       │     │                  │         7458c822c34ced1cb83 
│                       │     │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                       │     │                            af654c05cbfd33e388d 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:7f5112f22e7fa42fd889aa7b758cc16a633d3c8d07d7b5428496ba
│                       │     │                   0ef74cf28a 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs                  
│                       │     │                  ───────
│                       │     │                  CWE-416
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References                                                                     
│                       │     │                  ──────────────────────────────────────────────────────────────
│                       │     │                  https://access.redhat.com/security/cve/CVE-2026-107493        
│                       │     │                  https://github.com/openssl/openssl/commit/0486dfadfec558e1808f
│                       │     │                  59d35a8d79e541c4e7d7                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c57a5ccf0c060755b549
│                       │     │                  4a6870922b7c6cdd7dd8                                          
│                       │     │                  https://github.com/openssl/openssl/commit/c8f6d04f8e6d40b1bf83
│                       │     │                  334e4a2ec9daf5943a3d                                          
│                       │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-107493              
│                       │     │                                                                                
│                       │     │                  https://openssl-library.org/news/secadv/20261117.txt          
│                       │     │                                                                                
│                       │     │                  https://www.cve.org/CVERecord?id=CVE-2026-107493              
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ╰ [8] ╭ VulnerabilityID : CVE-2026-140044 
│                             ├ PkgID           : ssl_client@1.38.0-r8 
│                             ├ PkgName         : ssl_client 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r8?arch=x86_64&distro
│                             │                  │       =3.25.0_alpha20260805 
│                             │                  ╰ UID : 6b4366108456c2d9 
│                             ├ InstalledVersion: 1.38.0-r8 
│                             ├ FixedVersion    : 1.38.0-r9 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:d14e335d370b10989454c7061d437d477f029370209b8
│                             │                  │         7458c822c34ced1cb83 
│                             │                  ╰ DiffID: sha256:0d45efc6de633e0470258742678b5d5b096c74a2e7cf2
│                             │                            af654c05cbfd33e388d 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:2a6e60703b04511515309acc753afae0ef6cf62448b23a8d3d836d
│                             │                   a6799e236e 
│                             ╰ Severity        : UNKNOWN 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
