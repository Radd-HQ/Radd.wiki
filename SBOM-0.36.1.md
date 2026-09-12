# SBOM 0.36.1

Every dependency **Radd 0.36.1** ships: 1088 components, catalogued by `syft 1.51.1` when the tag was built, rendered from the two CycloneDX documents attached to [the release](https://github.com/Radd-HQ/Radd/releases/tag/v0.36.1).

Two documents, because no single scan sees the whole product: the runtime image carries the BUILT web bundle, so cataloguing it finds Debian, Python and the Rust crates read out of binaries — and never the npm tree, which is catalogued separately from `web/package-lock.json` (production dependencies only).

| Section | Components |
| --- | ---: |
| Debian packages | 104 |
| Python packages | 74 |
| npm packages | 387 |
| Rust crates | 520 |
| Other | 3 |
| **Total** | **1088** |

Raw documents: [radd-0.36.1-image.cdx.json](https://github.com/Radd-HQ/Radd/releases/download/v0.36.1/radd-0.36.1-image.cdx.json) · [radd-0.36.1-web.cdx.json](https://github.com/Radd-HQ/Radd/releases/download/v0.36.1/radd-0.36.1-web.cdx.json)

## Debian packages (104)

| Package | Version | License |
| --- | --- | --- |
| `adduser` | `3.152` | GPL-2.0-only, GPL-2.0-or-later |
| `apt` | `3.0.3` | BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later, curl, Expat |
| `base-files` | `13.8+deb13u6` | GPL-2.0-or-later, GPL, verbatim |
| `base-passwd` | `3.6.7` | GPL-2.0-only, public-domain |
| `bash` | `5.2.37-2+b9` | BSD-4-Clause-UC, GFDL-1.3-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, Latex2e, GFDL-NIV-1.3, MIT-like, permissive |
| `bsdutils` | `1:2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `ca-certificates` | `20250419` | GPL-2.0-only, GPL-2.0-or-later, MPL-2.0 |
| `coreutils` | `9.7-3` | BSD-4-Clause-UC, FSFULLR, GFDL-1.3-only, GPL-3.0-only, GPL-3.0-or-later, ISC, GFDL-NIV-1.3 |
| `dash` | `0.5.12-12` | BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later, public-domain |
| `debconf` | `1.5.91` | BSD-2-Clause |
| `debian-archive-keyring` | `2025.1` | sha256:8f918c0bebd1454a084698a95c09d9a03cec8453dad1fc6eab9e6427da9d33a9 |
| `debianutils` | `5.23.2` | GPL-2.0-only, GPL-2.0-or-later, SMAIL-GPL, public-domain |
| `diffutils` | `1:3.10-4` | FSFAP, FSFULLR, GFDL-1.3-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, X11, GFDL-NIV-1.3, public-domain |
| `dpkg` | `1.22.22` | GPL-2.0-only, GPL-2.0-or-later, public-domain-s-s-d |
| `findutils` | `4.10.0-3` | BSD-3-Clause, FSFAP, FSFULLR, GFDL-1.3-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, X11, GFDL-NIV-1.3+, GPL, LGPL, public-domain |
| `gcc-14-base` | `14.2.0-19` | sha256:20390f8a6f3b1e4d7cb45dd8652dabb259bbef688cbad839bcdb0b9ba7252f79 |
| `grep` | `3.11-4` | GPL-3.0-only, GPL-3.0-or-later |
| `gzip` | `1.13-1` | GPL-3.0-only, GPL-3.0-or-later, FSF-manpages, GFDL-1.3+-no-invariant, GFDL-3 |
| `hostname` | `3.25` | GPL-2.0-only |
| `init-system-helpers` | `1.69~deb13u1` | BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later |
| `libacl1` | `2.3.2-2+b1` | GPL-2.0-only, GPL-2.0-or-later, LGPL-2.0-or-later, LGPL-2.1-only |
| `libapt-pkg7.0` | `3.0.3` | BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later, curl, Expat |
| `libattr1` | `1:2.5.2-3` | GPL-2.0-only, GPL-2.0-or-later, LGPL-2.0-or-later, LGPL-2.1-only |
| `libaudit-common` | `1:4.0.2-2` | GPL-1.0-only, GPL-2.0-only, LGPL-2.1-only |
| `libaudit1` | `1:4.0.2-2+b2` | GPL-1.0-only, GPL-2.0-only, LGPL-2.1-only |
| `libblkid1` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `libbsd0` | `0.12.2-2` | BSD-2-Clause, BSD-3-Clause, Beerware, ISC, BSD-2-clause-author, BSD-2-clause-verbatim, BSD-3-clause-John-Birrell, BSD-3-clause-Regents, BSD-3-clause-author, BSD-5-clause-Peter-Wemm, Expat, ISC-Original, public-domain |
| `libbz2-1.0` | `1.0.8-6` | GPL-2.0-only, BSD-variant |
| `libc-bin` | `2.41-12+deb13u3` | BSD-2-Clause, BSL-1.0, FSFAP, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, SunPro, Unicode-DFS-2016, BSD-3-clause-Berkeley, BSD-3-clause-Carnegie, BSD-3-clause-Oracle, BSD-3-clause-WIDE, BSD-like-Spencer, CORE-MATH, Carnegie, DEC, GPL-2+-with-link-exception, IBM, Inner-Net, LGPL-2.1+-with-link-exception, MIT-like-Lord, PCRE, Univ-Coimbra, public-domain |
| `libc6` | `2.41-12+deb13u3` | BSD-2-Clause, BSL-1.0, FSFAP, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, SunPro, Unicode-DFS-2016, BSD-3-clause-Berkeley, BSD-3-clause-Carnegie, BSD-3-clause-Oracle, BSD-3-clause-WIDE, BSD-like-Spencer, CORE-MATH, Carnegie, DEC, GPL-2+-with-link-exception, IBM, Inner-Net, LGPL-2.1+-with-link-exception, MIT-like-Lord, PCRE, Univ-Coimbra, public-domain |
| `libcap-ng0` | `0.8.5-4+b1` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, LGPL-2.1-only, LGPL-2.1-or-later |
| `libcap2` | `1:2.75-10+deb13u1+b1` | BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later |
| `libcom-err2` | `1.47.2-3+b11` | 0BSD, Apache-2.0, BSD-3-Clause, GPL-2.0-only, GPL-2.0-or-later, ISC, Kazlib, LGPL-2.0-only, Latex2e, BSD-3-Clause-Variant, BSD-4-Clause-CMU, Expat, GPL |
| `libcrypt1` | `1:4.4.38-1` | sha256:5a5e7ca0e9f3f9679977e3a3e9ede45ad92885a3297ea78e766979f9866c5a16 |
| `libdb5.3t64` | `5.3.28+dfsg2-9` | BSD-3-Clause, GPL-3.0-only, MS-PL, Sleepycat, X11, Zlib, Artistic, BSD-3-clause-fjord, GPL, MIT-old, TCL-like |
| `libdebconfclient0` | `0.280` | BSD-2-Clause, GPL-2.0-only, GPL-2.0-or-later |
| `libffi8` | `3.4.8-2` | GPL-2.0-or-later, GPL-3.0-or-later, MPL-1.1, X11, Expat, GPL, public-domain |
| `libgcc-s1` | `14.2.0-19` | sha256:20390f8a6f3b1e4d7cb45dd8652dabb259bbef688cbad839bcdb0b9ba7252f79 |
| `libgdbm-compat4t64` | `1.24-2` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, GFDL-NIV-1.3+ |
| `libgdbm6t64` | `1.24-2` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, GFDL-NIV-1.3+ |
| `libgmp10` | `2:6.3.0+dfsg-3` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-3.0-only, LGPL-3.0-or-later |
| `libgssapi-krb5-2` | `1.21.3-5+deb13u1` | sha256:936728f4181718f42951b881c1e8f1386bf6b2723c4fbc533c374d6f42c71816 |
| `libhogweed6t64` | `3.10.1-1` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-3.0-or-later, Expat, GAP, GPL, LGPL, public-domain |
| `libk5crypto3` | `1.21.3-5+deb13u1` | sha256:936728f4181718f42951b881c1e8f1386bf6b2723c4fbc533c374d6f42c71816 |
| `libkeyutils1` | `1.6.3-6` | GPL-2.0-only, GPL-2.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later |
| `libkrb5-3` | `1.21.3-5+deb13u1` | sha256:936728f4181718f42951b881c1e8f1386bf6b2723c4fbc533c374d6f42c71816 |
| `libkrb5support0` | `1.21.3-5+deb13u1` | sha256:936728f4181718f42951b881c1e8f1386bf6b2723c4fbc533c374d6f42c71816 |
| `liblastlog2-2` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `libldap2` | `2.6.10+dfsg-1` | BSD-3-Clause, Beerware, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, BSD-3-clause-California, BSD-3-clause-variant, BSD-4-clause-California, Expat, Expat-ISC, Expat-UNM, F5, FSF-unlimited, JCG, MIT-XC, NeoSoft-permissive, OpenLDAP-2.8, UMich, public-domain |
| `liblz4-1` | `1.10.0-4` | BSD-2-Clause, GPL-2.0-only, GPL-2.0-or-later |
| `liblzma5` | `5.8.1-1+deb13u1` | 0BSD, FSFUL, FSFULLR, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, LGPL-2.1-only, LGPL-2.1-or-later, GPL-3.0-or-later-WITH-Autoconf-exception-macro, PD, PD-debian, noderivs, permissive-nowarranty |
| `libmd0` | `1.1.0-2+b1` | BSD-2-Clause, BSD-3-Clause, Beerware, ISC, BSD-3-clause-Aaron-D-Gifford, public-domain-md4, public-domain-md5, public-domain-sha1 |
| `libmount1` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `libncursesw6` | `6.5+20250216-2` | BSD-3-Clause, X11, MIT/X11 |
| `libnettle8t64` | `3.10.1-1` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-3.0-or-later, Expat, GAP, GPL, LGPL, public-domain |
| `libpam-modules` | `1.7.0-5` | BSD-3-Clause, Beerware, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, BSD-tcp_wrappers, public-domain |
| `libpam-modules-bin` | `1.7.0-5` | BSD-3-Clause, Beerware, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, BSD-tcp_wrappers, public-domain |
| `libpam-runtime` | `1.7.0-5` | BSD-3-Clause, Beerware, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, BSD-tcp_wrappers, public-domain |
| `libpam0g` | `1.7.0-5` | BSD-3-Clause, Beerware, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.0-only, LGPL-2.0-or-later, BSD-tcp_wrappers, public-domain |
| `libpcre2-8-0` | `10.46-1~deb13u1` | BSD-2-Clause, BSD-3-Clause, X11, BSD-3-clause-Cambridge, public-domain |
| `libperl5.40` | `5.40.1-6` | Artistic-2.0, Artistic-dist, BSD-3-Clause, FSFAP, GPL-1.0-only, GPL-1.0-or-later, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, Zlib, Artistic, BSD-3-clause-GENERIC, BSD-3-clause-with-weird-numbering, BSD-4-clause-POWERDOG, BZIP, DONT-CHANGE-THE-GPL, Expat, GPL-3+-WITH-BISON-EXCEPTION, REGCOMP, REGCOMP,, SDBM-PUBLIC-DOMAIN, TEXT-TABS, Unicode |
| `libpq5` | `17.11-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, GPL-1.0-only, PostgreSQL, TCL, Artistic, Custom-Unicode, Custom-pg_dump, Custom-regex, double-metaphone, nagaysau-ishii |
| `libreadline8t64` | `8.2-6` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, GFDL, GFDL-NIV-1.3+, ISC-no-attribution |
| `libsasl2-2` | `2.1.28+dfsg1-9` | BSD-2-Clause, BSD-3-Clause-Attribution, BSD-3-Clause, BSD-4-Clause-UC, FSFULLR, GPL-3.0-only, GPL-3.0-or-later, MIT-CMU, RSA-MD, BSD-2.2-clause, BSD-3-clause-JANET, BSD-3-clause-PADL, IBM-as-is, MIT-Export, MIT-OpenVision, OpenLDAP |
| `libsasl2-modules-db` | `2.1.28+dfsg1-9` | BSD-2-Clause, BSD-3-Clause-Attribution, BSD-3-Clause, BSD-4-Clause-UC, FSFULLR, GPL-3.0-only, GPL-3.0-or-later, MIT-CMU, RSA-MD, BSD-2.2-clause, BSD-3-clause-JANET, BSD-3-clause-PADL, IBM-as-is, MIT-Export, MIT-OpenVision, OpenLDAP |
| `libseccomp2` | `2.6.0-2` | LGPL-2.1-only |
| `libselinux1` | `3.8.1-1` | GPL-2.0-only, public-domain |
| `libsemanage-common` | `3.8.1-1` | GPL-2.0-only, LGPL-2.1-only, LGPL-2.1-or-later |
| `libsemanage2` | `3.8.1-1` | GPL-2.0-only, LGPL-2.1-only, LGPL-2.1-or-later |
| `libsepol2` | `3.8.1-1` | GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, Zlib |
| `libsmartcols1` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `libsqlite3-0` | `3.46.1-7+deb13u1` | GPL-2.0-only, GPL-2.0-or-later, public-domain |
| `libssl3t64` | `3.5.7-1~deb13u2` | Apache-2.0, GPL-1.0-only, GPL-1.0-or-later, Artistic |
| `libstdc++6` | `14.2.0-19` | sha256:20390f8a6f3b1e4d7cb45dd8652dabb259bbef688cbad839bcdb0b9ba7252f79 |
| `libsystemd0` | `257.13-1~deb13u1` | CC0-1.0, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, Expat, public-domain |
| `libtinfo6` | `6.5+20250216-2` | BSD-3-Clause, X11, MIT/X11 |
| `libudev1` | `257.13-1~deb13u1` | CC0-1.0, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, Expat, public-domain |
| `libuuid1` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `libxxhash0` | `0.8.3-2` | BSD-2-Clause, GPL-2.0-only, GPL-2.0-or-later |
| `libzstd1` | `1.5.7+dfsg-1` | BSD-3-Clause, GPL-2.0-only, Zlib, Expat |
| `login` | `1:4.16.0-2+really2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `login.defs` | `1:4.17.4-2` | BSD-3-Clause, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later |
| `mawk` | `1.3.4.20250131-1` | CC-BY-3.0, GPL-2.0-only, X11 |
| `mount` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `ncurses-base` | `6.5+20250216-2` | BSD-3-Clause, X11, MIT/X11 |
| `ncurses-bin` | `6.5+20250216-2` | BSD-3-Clause, X11, MIT/X11 |
| `netbase` | `6.5` | GPL-2.0-only |
| `openssl` | `3.5.7-1~deb13u2` | Apache-2.0, GPL-1.0-only, GPL-1.0-or-later, Artistic |
| `openssl-provider-legacy` | `3.5.7-1~deb13u2` | Apache-2.0, GPL-1.0-only, GPL-1.0-or-later, Artistic |
| `passwd` | `1:4.17.4-2` | BSD-3-Clause, GPL-1.0-only, GPL-2.0-only, GPL-2.0-or-later |
| `perl` | `5.40.1-6` | Artistic-2.0, Artistic-dist, BSD-3-Clause, FSFAP, GPL-1.0-only, GPL-1.0-or-later, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, Zlib, Artistic, BSD-3-clause-GENERIC, BSD-3-clause-with-weird-numbering, BSD-4-clause-POWERDOG, BZIP, DONT-CHANGE-THE-GPL, Expat, GPL-3+-WITH-BISON-EXCEPTION, REGCOMP, REGCOMP,, SDBM-PUBLIC-DOMAIN, TEXT-TABS, Unicode |
| `perl-base` | `5.40.1-6` | Artistic-2.0, Artistic-dist, BSD-3-Clause, FSFAP, GPL-1.0-only, GPL-1.0-or-later, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, Zlib, Artistic, BSD-3-clause-GENERIC, BSD-3-clause-with-weird-numbering, BSD-4-clause-POWERDOG, BZIP, DONT-CHANGE-THE-GPL, Expat, GPL-3+-WITH-BISON-EXCEPTION, REGCOMP, REGCOMP,, SDBM-PUBLIC-DOMAIN, TEXT-TABS, Unicode |
| `perl-modules-5.40` | `5.40.1-6` | Artistic-2.0, Artistic-dist, BSD-3-Clause, FSFAP, GPL-1.0-only, GPL-1.0-or-later, GPL-2.0-only, GPL-2.0-or-later, LGPL-2.1-only, Zlib, Artistic, BSD-3-clause-GENERIC, BSD-3-clause-with-weird-numbering, BSD-4-clause-POWERDOG, BZIP, DONT-CHANGE-THE-GPL, Expat, GPL-3+-WITH-BISON-EXCEPTION, REGCOMP, REGCOMP,, SDBM-PUBLIC-DOMAIN, TEXT-TABS, Unicode |
| `postgresql-client-17` | `17.11-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, GPL-1.0-only, PostgreSQL, TCL, Artistic, Custom-Unicode, Custom-pg_dump, Custom-regex, double-metaphone, nagaysau-ishii |
| `postgresql-client-common` | `278` | GPL-2.0-only, GPL-2.0-or-later |
| `readline-common` | `8.2-6` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, GFDL, GFDL-NIV-1.3+, ISC-no-attribution |
| `sed` | `4.9-2+deb13u1` | BSD-4-Clause-UC, BSL-1.0, GFDL-1.3-only, GPL-3.0-only, GPL-3.0-or-later, ISC, X11, GFDL-NIV-1.3+, pcre |
| `sensible-utils` | `0.0.25` | GPL-2.0-only, GPL-2.0-or-later, All-permissive, configure, installsh |
| `sqv` | `1.3.0-3+b2` | LGPL-2.0-only, LGPL-2.0-or-later |
| `sysvinit-utils` | `3.14-4` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, LGPL-2.1-only, LGPL-2.1-or-later |
| `tar` | `1.35+dfsg-3.1` | GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later |
| `tzdata` | `2026b-0+deb13u1` | public-domain |
| `util-linux` | `2.41.5-0+deb13u1` | BSD-2-Clause, BSD-3-Clause, BSD-4-Clause, GPL-2.0-only, GPL-2.0-or-later, GPL-3.0-only, GPL-3.0-or-later, ISC, LGPL-2.0-only, LGPL-2.0-or-later, LGPL-2.1-only, LGPL-2.1-or-later, LGPL-3.0-only, LGPL-3.0-or-later, BSLA, Expat, LGPL, public-domain |
| `zlib1g` | `1:1.3.dfsg+really1.3.1-1+b1` | Zlib |

## Python packages (74)

| Package | Version | License |
| --- | --- | --- |
| `alembic` | `1.18.5` | MIT |
| `annotated-doc` | `0.0.4` | MIT |
| `annotated-types` | `0.7.0` |  |
| `anyio` | `4.14.2` | MIT |
| `argon2-cffi` | `25.1.0` | MIT |
| `argon2-cffi-bindings` | `25.1.0` | MIT |
| `certifi` | `2026.6.17` | MPL-2.0 |
| `cffi` | `2.1.0` | MIT-0 |
| `charset-normalizer` | `3.4.9` | MIT |
| `click` | `8.4.2` | BSD-3-Clause |
| `croniter` | `6.2.4` | MIT |
| `cryptography` | `50.0.0` | Apache-2.0 OR BSD-3-Clause |
| `editables` | `0.6` |  |
| `fastapi` | `0.139.2` | MIT |
| `fastembed` | `0.8.0` | Apache License |
| `filelock` | `3.32.0` | MIT |
| `flatbuffers` | `25.12.19` | Apache 2.0 |
| `fsspec` | `2026.7.0` | BSD-3-Clause |
| `greenlet` | `3.5.3` | MIT AND PSF-2.0 |
| `h11` | `0.16.0` | MIT |
| `hatchling` | `1.32.0` | MIT |
| `hf-xet` | `1.5.2` | Apache-2.0 |
| `httpcore` | `1.0.9` | BSD-3-Clause |
| `httptools` | `0.8.0` | MIT |
| `httpx` | `0.28.1` | BSD-3-Clause |
| `huggingface-hub` | `1.25.1` | Apache-2.0 |
| `idna` | `3.18` | BSD-3-Clause |
| `ldap3` | `2.9.1` | LGPL v3 |
| `loguru` | `0.7.3` |  |
| `mako` | `1.3.12` | MIT |
| `markupsafe` | `3.0.3` | BSD-3-Clause |
| `minio` | `7.2.20` | Apache-2.0 |
| `mmh3` | `5.2.1` | MIT |
| `numpy` | `2.5.1` | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| `onnxruntime` | `1.28.0` | MIT License |
| `orjson` | `3.11.9` | MPL-2.0 AND (Apache-2.0 OR MIT) |
| `packaging` | `26.2` | Apache-2.0 OR BSD-2-Clause |
| `packaging` | `26.3` | Apache-2.0 OR BSD-2-Clause |
| `pathspec` | `1.1.1` |  |
| `pillow` | `12.3.0` | MIT-CMU |
| `pip` | `26.2.1` | MIT |
| `pluggy` | `1.6.0` | MIT |
| `protobuf` | `7.35.1` | 3-Clause BSD License |
| `psycopg` | `3.3.4` | LGPL-3.0-only |
| `psycopg-binary` | `3.3.4` | LGPL-3.0-only |
| `pwdlib` | `0.3.0` |  |
| `py-rust-stemmers` | `0.1.8` |  |
| `pyasn1` | `0.6.4` | BSD-2-Clause |
| `pycparser` | `3.0` | BSD-3-Clause |
| `pycryptodome` | `3.23.0` | BSD, Public Domain |
| `pydantic` | `2.13.4` | MIT |
| `pydantic-core` | `2.46.4` | MIT |
| `pydantic-settings` | `2.14.2` | MIT |
| `pyjwt` | `2.13.0` | MIT |
| `python-dateutil` | `2.9.0.post0` | Dual License |
| `python-dotenv` | `1.2.2` | BSD-3-Clause |
| `python-multipart` | `0.0.32` | Apache-2.0 |
| `pyyaml` | `6.0.3` | MIT |
| `radd-server` | `0.1.0` | AGPL-3.0-only |
| `requests` | `2.34.2` | Apache-2.0 |
| `six` | `1.17.0` | MIT |
| `sqlalchemy` | `2.0.51` | MIT |
| `starlette` | `1.3.1` | BSD-3-Clause |
| `tokenizers` | `0.23.1` |  |
| `tomlkit` | `0.15.1` | MIT |
| `tqdm` | `4.70.0` | MPL-2.0 AND MIT |
| `trove-classifiers` | `2026.6.1.19` |  |
| `typing-extensions` | `4.16.0` | PSF-2.0 |
| `typing-inspection` | `0.4.2` | MIT |
| `urllib3` | `2.7.0` | MIT |
| `uvicorn` | `0.51.0` | BSD-3-Clause |
| `uvloop` | `0.22.1` | MIT License |
| `watchfiles` | `1.2.0` | MIT |
| `websockets` | `16.1` | BSD-3-Clause |

## npm packages (387)

| Package | Version | License |
| --- | --- | --- |
| `@antfu/install-pkg` | `1.1.0` | MIT |
| `@babel/helper-string-parser` | `7.29.7` | MIT |
| `@babel/helper-validator-identifier` | `7.29.7` | MIT |
| `@babel/parser` | `7.29.8` | MIT |
| `@babel/types` | `7.29.8` | MIT |
| `@braintree/sanitize-url` | `7.1.2` | MIT |
| `@chevrotain/types` | `11.1.2` | Apache-2.0 |
| `@codemirror/autocomplete` | `6.20.3` | MIT |
| `@codemirror/commands` | `6.10.4` | MIT |
| `@codemirror/lang-angular` | `0.1.4` | MIT |
| `@codemirror/lang-cpp` | `6.0.3` | MIT |
| `@codemirror/lang-css` | `6.3.1` | MIT |
| `@codemirror/lang-go` | `6.0.1` | MIT |
| `@codemirror/lang-html` | `6.4.11` | MIT |
| `@codemirror/lang-java` | `6.0.2` | MIT |
| `@codemirror/lang-javascript` | `6.2.5` | MIT |
| `@codemirror/lang-jinja` | `6.0.1` | MIT |
| `@codemirror/lang-json` | `6.0.2` | MIT |
| `@codemirror/lang-less` | `6.0.2` | MIT |
| `@codemirror/lang-liquid` | `6.3.2` | MIT |
| `@codemirror/lang-markdown` | `6.5.1` | MIT |
| `@codemirror/lang-php` | `6.0.2` | MIT |
| `@codemirror/lang-python` | `6.2.1` | MIT |
| `@codemirror/lang-rust` | `6.0.2` | MIT |
| `@codemirror/lang-sass` | `6.0.2` | MIT |
| `@codemirror/lang-sql` | `6.10.0` | MIT |
| `@codemirror/lang-vue` | `0.1.3` | MIT |
| `@codemirror/lang-wast` | `6.0.2` | MIT |
| `@codemirror/lang-xml` | `6.1.0` | MIT |
| `@codemirror/lang-yaml` | `6.1.3` | MIT |
| `@codemirror/language` | `6.12.4` | MIT |
| `@codemirror/language-data` | `6.5.2` | MIT |
| `@codemirror/legacy-modes` | `6.5.3` | MIT |
| `@codemirror/lint` | `6.9.7` | MIT |
| `@codemirror/state` | `6.7.1` | MIT |
| `@codemirror/view` | `6.43.7` | MIT |
| `@floating-ui/core` | `1.8.0` | MIT |
| `@floating-ui/dom` | `1.8.0` | MIT |
| `@floating-ui/utils` | `0.2.12` | MIT |
| `@iconify/types` | `2.0.0` | MIT |
| `@iconify/utils` | `3.1.4` | MIT |
| `@jridgewell/sourcemap-codec` | `1.5.5` | MIT |
| `@lezer/common` | `1.5.2` | MIT |
| `@lezer/cpp` | `1.1.6` | MIT |
| `@lezer/css` | `1.3.4` | MIT |
| `@lezer/go` | `1.0.1` | MIT |
| `@lezer/highlight` | `1.2.3` | MIT |
| `@lezer/html` | `1.3.13` | MIT |
| `@lezer/java` | `1.1.3` | MIT |
| `@lezer/javascript` | `1.5.4` | MIT |
| `@lezer/json` | `1.0.3` | MIT |
| `@lezer/lr` | `1.4.10` | MIT |
| `@lezer/markdown` | `1.7.2` | MIT |
| `@lezer/php` | `1.0.5` | MIT |
| `@lezer/python` | `1.1.19` | MIT |
| `@lezer/rust` | `1.0.2` | MIT |
| `@lezer/sass` | `1.1.0` | MIT |
| `@lezer/xml` | `1.0.6` | MIT |
| `@lezer/yaml` | `1.0.4` | MIT |
| `@marijn/find-cluster-break` | `1.0.3` | MIT |
| `@mermaid-js/parser` | `1.2.0` | MIT |
| `@milkdown/components` | `7.21.3` | MIT |
| `@milkdown/core` | `7.21.3` | MIT |
| `@milkdown/ctx` | `7.21.3` | MIT |
| `@milkdown/exception` | `7.21.3` | MIT |
| `@milkdown/kit` | `7.21.3` | MIT |
| `@milkdown/plugin-block` | `7.21.3` | MIT |
| `@milkdown/plugin-clipboard` | `7.21.3` | MIT |
| `@milkdown/plugin-cursor` | `7.21.3` | MIT |
| `@milkdown/plugin-diff` | `7.21.3` | MIT |
| `@milkdown/plugin-history` | `7.21.3` | MIT |
| `@milkdown/plugin-indent` | `7.21.3` | MIT |
| `@milkdown/plugin-listener` | `7.21.3` | MIT |
| `@milkdown/plugin-slash` | `7.21.3` | MIT |
| `@milkdown/plugin-streaming` | `7.21.3` | MIT |
| `@milkdown/plugin-tooltip` | `7.21.3` | MIT |
| `@milkdown/plugin-trailing` | `7.21.3` | MIT |
| `@milkdown/plugin-upload` | `7.21.3` | MIT |
| `@milkdown/preset-commonmark` | `7.21.3` | MIT |
| `@milkdown/preset-gfm` | `7.21.3` | MIT |
| `@milkdown/prose` | `7.21.3` | MIT |
| `@milkdown/transformer` | `7.21.3` | MIT |
| `@milkdown/utils` | `7.21.3` | MIT |
| `@ocavue/utils` | `1.7.0` | MIT |
| `@prosemirror-adapter/core` | `0.5.5` | MIT |
| `@prosemirror-adapter/react` | `0.5.5` | MIT |
| `@radd-plugin-ui/approvals` | `1.0.0` | AGPL-3.0-only |
| `@radd-plugin-ui/csat` | `1.0.0` | AGPL-3.0-only |
| `@radd-plugin-ui/mailintake` | `1.0.0` | AGPL-3.0-only |
| `@radd-plugin-ui/milestones` | `1.0.0` | AGPL-3.0-only |
| `@radd-plugin-ui/participants` | `1.0.0` | AGPL-3.0-only |
| `@radd/plugin-sdk` | `1.0.0` | Apache-2.0 |
| `@radd/plugin-sdk` | `UNKNOWN` |  |
| `@tanstack/history` | `1.162.0` | MIT |
| `@tanstack/query-core` | `5.101.2` | MIT |
| `@tanstack/react-query` | `5.101.2` | MIT |
| `@tanstack/react-router` | `1.170.18` | MIT |
| `@tanstack/react-store` | `0.9.3` | MIT |
| `@tanstack/router-core` | `1.171.15` | MIT |
| `@tanstack/store` | `0.9.3` | MIT |
| `@types/d3` | `7.4.3` | MIT |
| `@types/d3-array` | `3.2.2` | MIT |
| `@types/d3-axis` | `3.0.6` | MIT |
| `@types/d3-brush` | `3.0.6` | MIT |
| `@types/d3-chord` | `3.0.6` | MIT |
| `@types/d3-color` | `3.1.3` | MIT |
| `@types/d3-contour` | `3.0.6` | MIT |
| `@types/d3-delaunay` | `6.0.4` | MIT |
| `@types/d3-dispatch` | `3.0.7` | MIT |
| `@types/d3-drag` | `3.0.7` | MIT |
| `@types/d3-dsv` | `3.0.7` | MIT |
| `@types/d3-ease` | `3.0.2` | MIT |
| `@types/d3-fetch` | `3.0.7` | MIT |
| `@types/d3-force` | `3.0.10` | MIT |
| `@types/d3-format` | `3.0.4` | MIT |
| `@types/d3-geo` | `3.1.1` | MIT |
| `@types/d3-hierarchy` | `3.1.7` | MIT |
| `@types/d3-interpolate` | `3.0.4` | MIT |
| `@types/d3-path` | `3.1.1` | MIT |
| `@types/d3-polygon` | `3.0.2` | MIT |
| `@types/d3-quadtree` | `3.0.6` | MIT |
| `@types/d3-random` | `3.0.4` | MIT |
| `@types/d3-scale` | `4.0.9` | MIT |
| `@types/d3-scale-chromatic` | `3.1.0` | MIT |
| `@types/d3-selection` | `3.0.11` | MIT |
| `@types/d3-shape` | `3.1.8` | MIT |
| `@types/d3-time` | `3.0.4` | MIT |
| `@types/d3-time-format` | `4.0.3` | MIT |
| `@types/d3-timer` | `3.0.2` | MIT |
| `@types/d3-transition` | `3.0.9` | MIT |
| `@types/d3-zoom` | `3.0.8` | MIT |
| `@types/debug` | `4.1.13` | MIT |
| `@types/estree` | `1.0.9` | MIT |
| `@types/estree-jsx` | `1.0.5` | MIT |
| `@types/geojson` | `7946.0.16` | MIT |
| `@types/hast` | `3.0.5` | MIT |
| `@types/lodash` | `4.17.25` | MIT |
| `@types/lodash-es` | `4.17.12` | MIT |
| `@types/mdast` | `4.0.4` | MIT |
| `@types/ms` | `2.1.0` | MIT |
| `@types/react` | `19.2.17` | MIT |
| `@types/react-dom` | `19.2.3` | MIT |
| `@types/trusted-types` | `2.0.7` | MIT |
| `@types/unist` | `2.0.11` | MIT |
| `@types/unist` | `3.0.3` | MIT |
| `@typescript/typescript-aix-ppc64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-darwin-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-darwin-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-freebsd-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-freebsd-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-arm` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-loong64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-mips64el` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-ppc64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-riscv64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-s390x` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-linux-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-netbsd-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-netbsd-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-openbsd-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-openbsd-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-sunos-x64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-win32-arm64` | `7.0.2` | Apache-2.0 |
| `@typescript/typescript-win32-x64` | `7.0.2` | Apache-2.0 |
| `@ungap/structured-clone` | `1.3.3` | ISC |
| `@upsetjs/venn.js` | `2.0.0` | MIT |
| `@vue/compiler-core` | `3.5.40` | MIT |
| `@vue/compiler-dom` | `3.5.40` | MIT |
| `@vue/compiler-sfc` | `3.5.40` | MIT |
| `@vue/compiler-ssr` | `3.5.40` | MIT |
| `@vue/reactivity` | `3.5.40` | MIT |
| `@vue/runtime-core` | `3.5.40` | MIT |
| `@vue/runtime-dom` | `3.5.40` | MIT |
| `@vue/server-renderer` | `3.5.40` | MIT |
| `@vue/shared` | `3.5.40` | MIT |
| `@xyflow/react` | `12.11.2` | MIT |
| `@xyflow/system` | `0.0.79` | MIT |
| `bail` | `2.0.2` | MIT |
| `ccount` | `2.0.1` | MIT |
| `character-entities` | `2.0.2` | MIT |
| `character-entities-html4` | `2.1.0` | MIT |
| `character-entities-legacy` | `3.0.0` | MIT |
| `character-reference-invalid` | `2.0.1` | MIT |
| `classcat` | `5.0.5` | MIT |
| `clsx` | `2.1.1` | MIT |
| `comma-separated-tokens` | `2.0.3` | MIT |
| `commander` | `7.2.0` | MIT |
| `commander` | `8.3.0` | MIT |
| `cookie-es` | `3.1.1` | MIT |
| `cose-base` | `1.0.3` | MIT |
| `cose-base` | `2.2.0` | MIT |
| `crelt` | `1.0.7` | MIT |
| `csstype` | `3.2.3` | MIT |
| `cytoscape` | `3.34.0` | MIT |
| `cytoscape-cose-bilkent` | `4.1.0` | MIT |
| `cytoscape-fcose` | `2.2.0` | MIT |
| `d3` | `7.9.0` | ISC |
| `d3-array` | `2.12.1` | BSD-3-Clause |
| `d3-array` | `3.2.4` | ISC |
| `d3-axis` | `3.0.0` | ISC |
| `d3-brush` | `3.0.0` | ISC |
| `d3-chord` | `3.0.1` | ISC |
| `d3-color` | `3.1.0` | ISC |
| `d3-contour` | `4.0.2` | ISC |
| `d3-delaunay` | `6.0.4` | ISC |
| `d3-dispatch` | `3.0.1` | ISC |
| `d3-drag` | `3.0.0` | ISC |
| `d3-dsv` | `3.0.1` | ISC |
| `d3-ease` | `3.0.1` | BSD-3-Clause |
| `d3-fetch` | `3.0.1` | ISC |
| `d3-force` | `3.0.0` | ISC |
| `d3-format` | `3.1.2` | ISC |
| `d3-geo` | `3.1.1` | ISC |
| `d3-hierarchy` | `3.1.2` | ISC |
| `d3-interpolate` | `3.0.1` | ISC |
| `d3-path` | `1.0.9` | BSD-3-Clause |
| `d3-path` | `3.1.0` | ISC |
| `d3-polygon` | `3.0.1` | ISC |
| `d3-quadtree` | `3.0.1` | ISC |
| `d3-random` | `3.0.1` | ISC |
| `d3-sankey` | `0.12.3` | BSD-3-Clause |
| `d3-scale` | `4.0.2` | ISC |
| `d3-scale-chromatic` | `3.1.0` | ISC |
| `d3-selection` | `3.0.0` | ISC |
| `d3-shape` | `1.3.7` | BSD-3-Clause |
| `d3-shape` | `3.2.0` | ISC |
| `d3-time` | `3.1.0` | ISC |
| `d3-time-format` | `4.1.0` | ISC |
| `d3-timer` | `3.0.1` | ISC |
| `d3-transition` | `3.0.1` | ISC |
| `d3-zoom` | `3.0.0` | ISC |
| `dagre-d3-es` | `7.0.14` | MIT |
| `dayjs` | `1.11.21` | MIT |
| `debug` | `4.4.3` | MIT |
| `decode-named-character-reference` | `1.3.0` | MIT |
| `delaunator` | `5.1.0` | ISC |
| `dequal` | `2.0.3` | MIT |
| `devlop` | `1.1.0` | MIT |
| `dompurify` | `3.4.13` | MPL-2.0 OR Apache-2.0 |
| `entities` | `7.0.1` | BSD-2-Clause |
| `es-toolkit` | `1.50.0` | MIT |
| `escape-string-regexp` | `5.0.0` | MIT |
| `estree-util-is-identifier-name` | `3.0.0` | MIT |
| `estree-walker` | `2.0.2` | MIT |
| `extend` | `3.0.2` | MIT |
| `hachure-fill` | `0.5.2` | MIT |
| `hast-util-to-jsx-runtime` | `2.3.6` | MIT |
| `hast-util-whitespace` | `3.0.0` | MIT |
| `html-url-attributes` | `3.0.1` | MIT |
| `iconv-lite` | `0.6.3` | MIT |
| `import-meta-resolve` | `4.2.0` | MIT |
| `inline-style-parser` | `0.2.7` | MIT |
| `internmap` | `1.0.1` | ISC |
| `internmap` | `2.0.3` | ISC |
| `is-alphabetical` | `2.0.1` | MIT |
| `is-alphanumerical` | `2.0.1` | MIT |
| `is-decimal` | `2.0.1` | MIT |
| `is-hexadecimal` | `2.0.1` | MIT |
| `is-plain-obj` | `4.1.0` | MIT |
| `isbot` | `5.2.1` | Unlicense |
| `katex` | `0.16.47` | MIT |
| `khroma` | `2.1.0` |  |
| `layout-base` | `1.0.2` | MIT |
| `layout-base` | `2.0.1` | MIT |
| `lodash-es` | `4.18.1` | MIT |
| `longest-streak` | `3.1.0` | MIT |
| `lucide-react` | `1.25.0` | ISC |
| `magic-string` | `0.30.21` | MIT |
| `markdown-table` | `3.0.4` | MIT |
| `marked` | `16.4.2` | MIT |
| `mdast-util-definitions` | `6.0.0` | MIT |
| `mdast-util-find-and-replace` | `3.0.2` | MIT |
| `mdast-util-from-markdown` | `2.0.3` | MIT |
| `mdast-util-gfm` | `3.1.0` | MIT |
| `mdast-util-gfm-autolink-literal` | `2.0.1` | MIT |
| `mdast-util-gfm-footnote` | `2.1.0` | MIT |
| `mdast-util-gfm-strikethrough` | `2.0.0` | MIT |
| `mdast-util-gfm-table` | `2.0.0` | MIT |
| `mdast-util-gfm-task-list-item` | `2.0.0` | MIT |
| `mdast-util-mdx-expression` | `2.0.1` | MIT |
| `mdast-util-mdx-jsx` | `3.2.0` | MIT |
| `mdast-util-mdxjs-esm` | `2.0.1` | MIT |
| `mdast-util-phrasing` | `4.1.0` | MIT |
| `mdast-util-to-hast` | `13.2.1` | MIT |
| `mdast-util-to-markdown` | `2.1.2` | MIT |
| `mdast-util-to-string` | `4.0.0` | MIT |
| `mermaid` | `11.16.1` | MIT |
| `micromark` | `4.0.2` | MIT |
| `micromark-core-commonmark` | `2.0.3` | MIT |
| `micromark-extension-gfm` | `3.0.0` | MIT |
| `micromark-extension-gfm-autolink-literal` | `2.1.0` | MIT |
| `micromark-extension-gfm-footnote` | `2.1.0` | MIT |
| `micromark-extension-gfm-strikethrough` | `2.1.0` | MIT |
| `micromark-extension-gfm-table` | `2.1.1` | MIT |
| `micromark-extension-gfm-tagfilter` | `2.0.0` | MIT |
| `micromark-extension-gfm-task-list-item` | `2.1.0` | MIT |
| `micromark-factory-destination` | `2.0.1` | MIT |
| `micromark-factory-label` | `2.0.1` | MIT |
| `micromark-factory-space` | `2.0.1` | MIT |
| `micromark-factory-title` | `2.0.1` | MIT |
| `micromark-factory-whitespace` | `2.0.1` | MIT |
| `micromark-util-character` | `2.1.1` | MIT |
| `micromark-util-chunked` | `2.0.1` | MIT |
| `micromark-util-classify-character` | `2.0.1` | MIT |
| `micromark-util-combine-extensions` | `2.0.1` | MIT |
| `micromark-util-decode-numeric-character-reference` | `2.0.2` | MIT |
| `micromark-util-decode-string` | `2.0.1` | MIT |
| `micromark-util-encode` | `2.0.1` | MIT |
| `micromark-util-html-tag-name` | `2.0.1` | MIT |
| `micromark-util-normalize-identifier` | `2.0.1` | MIT |
| `micromark-util-resolve-all` | `2.0.1` | MIT |
| `micromark-util-sanitize-uri` | `2.0.1` | MIT |
| `micromark-util-subtokenize` | `2.1.0` | MIT |
| `micromark-util-symbol` | `2.0.1` | MIT |
| `micromark-util-types` | `2.0.2` | MIT |
| `ms` | `2.1.3` | MIT |
| `nanoid` | `3.3.18` | MIT |
| `nanoid` | `5.1.16` | MIT |
| `orderedmap` | `2.1.1` | MIT |
| `package-manager-detector` | `1.8.0` | MIT |
| `parse-entities` | `4.0.2` | MIT |
| `path-data-parser` | `0.1.0` | MIT |
| `picocolors` | `1.1.1` | ISC |
| `points-on-curve` | `0.2.0` | MIT |
| `points-on-path` | `0.2.1` | MIT |
| `postcss` | `8.5.26` | MIT |
| `property-information` | `7.2.0` | MIT |
| `prosemirror-changeset` | `2.4.1` | MIT |
| `prosemirror-commands` | `1.7.1` | MIT |
| `prosemirror-drop-indicator` | `0.1.4` | MIT |
| `prosemirror-dropcursor` | `1.8.3` | MIT |
| `prosemirror-gapcursor` | `1.4.1` | MIT |
| `prosemirror-history` | `1.5.0` | MIT |
| `prosemirror-inputrules` | `1.5.1` | MIT |
| `prosemirror-keymap` | `1.2.3` | MIT |
| `prosemirror-model` | `1.25.11` | MIT |
| `prosemirror-safari-ime-span` | `1.0.2` | MIT |
| `prosemirror-schema-list` | `1.5.1` | MIT |
| `prosemirror-state` | `1.4.4` | MIT |
| `prosemirror-tables` | `1.8.5` | MIT |
| `prosemirror-transform` | `1.12.0` | MIT |
| `prosemirror-view` | `1.42.2` | MIT |
| `radd-web` | `0.1.0` | AGPL-3.0-only |
| `react` | `19.2.7` | MIT |
| `react-dom` | `19.2.7` | MIT |
| `react-markdown` | `10.1.0` | MIT |
| `remark` | `15.0.1` | MIT |
| `remark-gfm` | `4.0.1` | MIT |
| `remark-inline-links` | `7.0.0` | MIT |
| `remark-parse` | `11.0.0` | MIT |
| `remark-rehype` | `11.1.2` | MIT |
| `remark-stringify` | `11.0.0` | MIT |
| `robust-predicates` | `3.0.3` | Unlicense |
| `rope-sequence` | `1.3.4` | MIT |
| `roughjs` | `4.6.6` | MIT |
| `rw` | `1.3.3` | BSD-3-Clause |
| `safer-buffer` | `2.1.2` | MIT |
| `scheduler` | `0.27.0` | MIT |
| `seroval` | `1.5.5` | MIT |
| `seroval-plugins` | `1.5.5` | MIT |
| `source-map-js` | `1.2.1` | BSD-3-Clause |
| `space-separated-tokens` | `2.0.2` | MIT |
| `stringify-entities` | `4.0.4` | MIT |
| `style-mod` | `4.1.3` | MIT |
| `style-to-js` | `1.1.21` | MIT |
| `style-to-object` | `1.0.14` | MIT |
| `stylis` | `4.4.0` | MIT |
| `tinyexec` | `1.3.0` | MIT |
| `trim-lines` | `3.0.1` | MIT |
| `trough` | `2.2.0` | MIT |
| `ts-dedent` | `2.3.0` | MIT |
| `typescript` | `7.0.2` | Apache-2.0 |
| `unified` | `11.0.5` | MIT |
| `unist-util-is` | `6.0.1` | MIT |
| `unist-util-position` | `5.0.0` | MIT |
| `unist-util-stringify-position` | `4.0.0` | MIT |
| `unist-util-visit` | `5.1.0` | MIT |
| `unist-util-visit-parents` | `6.0.2` | MIT |
| `use-sync-external-store` | `1.6.0` | MIT |
| `uuid` | `14.0.1` | MIT |
| `vfile` | `6.0.3` | MIT |
| `vfile-message` | `4.0.3` | MIT |
| `vue` | `3.5.40` | MIT |
| `w3c-keyname` | `2.2.8` | MIT |
| `zustand` | `4.5.7` | MIT |
| `zwitch` | `2.0.4` | MIT |

## Rust crates (520)

| Package | Version | License |
| --- | --- | --- |
| `adler2` | `2.0.1` |  |
| `aes` | `0.8.4` |  |
| `aho-corasick` | `1.1.4` |  |
| `allocator-api2` | `0.2.21` |  |
| `ambient-authority` | `0.0.2` |  |
| `ambient-id` | `0.0.11` |  |
| `anstream` | `1.0.0` |  |
| `anstyle` | `1.0.14` |  |
| `anstyle-parse` | `1.0.0` |  |
| `anstyle-query` | `1.1.5` |  |
| `anyhow` | `1.0.104` |  |
| `archive-trait` | `0.0.14` |  |
| `arcstr` | `1.2.0` |  |
| `arrayref` | `0.3.9` |  |
| `arrayvec` | `0.7.8` |  |
| `asn1-rs` | `0.7.1` |  |
| `asn1-rs-impl` | `0.2.0` |  |
| `assert-json-diff` | `2.0.2` |  |
| `assert_cmd` | `2.2.2` |  |
| `assert_fs` | `1.1.4` |  |
| `astral-pubgrub` | `0.6.1` |  |
| `astral-reqwest-middleware` | `0.5.1` |  |
| `astral-reqwest-retry` | `0.9.1` |  |
| `astral-tl` | `0.8.0` |  |
| `astral-tokio-tar` | `0.7.0` |  |
| `astral-version-ranges` | `0.2.2` |  |
| `astral_async_http_range_reader` | `0.11.1` |  |
| `astral_async_zip` | `0.0.20` |  |
| `async-broadcast` | `0.7.2` |  |
| `async-channel` | `2.5.0` |  |
| `async-compression` | `0.4.19` |  |
| `async-recursion` | `1.1.1` |  |
| `async-trait` | `0.1.91` |  |
| `atomic-waker` | `1.1.2` |  |
| `aws-lc-rs` | `1.18.0` |  |
| `aws-lc-sys` | `0.44.0` |  |
| `base64` | `0.22.1` |  |
| `base64` | `0.23.1` |  |
| `base64ct` | `1.8.3` |  |
| `bitflags` | `1.3.2` |  |
| `bitflags` | `2.13.1` |  |
| `blake2` | `0.11.0-rc.6` |  |
| `blake3` | `1.8.6` |  |
| `block-buffer` | `0.10.4` |  |
| `block-buffer` | `0.12.1` |  |
| `block-padding` | `0.3.3` |  |
| `borrow-or-share` | `0.2.4` |  |
| `boxcar` | `0.2.14` |  |
| `bstr` | `1.12.1` |  |
| `bytecheck` | `0.8.3` |  |
| `bytes` | `1.12.1` |  |
| `cap-primitives` | `4.0.3` |  |
| `cap-std` | `4.0.3` |  |
| `cargo-util` | `0.2.30` |  |
| `cbc` | `0.1.2` |  |
| `cfg-if` | `1.0.4` |  |
| `charset` | `0.1.5` |  |
| `cipher` | `0.4.4` |  |
| `clap` | `4.6.6` |  |
| `clap_builder` | `4.6.6` |  |
| `clap_complete` | `4.6.0` |  |
| `clap_complete_command` | `0.6.1` |  |
| `clap_complete_nushell` | `4.6.0` |  |
| `clap_lex` | `1.1.0` |  |
| `cmov` | `0.5.4` |  |
| `colorchoice` | `1.0.5` |  |
| `concurrent-queue` | `2.5.0` |  |
| `configparser` | `3.2.0` |  |
| `console` | `0.16.4` |  |
| `const-oid` | `0.10.2` |  |
| `const-oid` | `0.9.6` |  |
| `const-random` | `0.1.18` |  |
| `constant_time_eq` | `0.4.2` |  |
| `cpufeatures` | `0.2.17` |  |
| `cpufeatures` | `0.3.0` |  |
| `crc32fast` | `1.5.0` |  |
| `crossbeam-channel` | `0.5.15` |  |
| `crossbeam-deque` | `0.8.6` |  |
| `crossbeam-epoch` | `0.9.18` |  |
| `crossbeam-utils` | `0.8.21` |  |
| `crypto-common` | `0.1.7` |  |
| `crypto-common` | `0.2.2` |  |
| `csv` | `1.4.0` |  |
| `csv-core` | `0.1.13` |  |
| `ctrlc` | `3.5.2` |  |
| `ctutils` | `0.4.2` |  |
| `cyclonedx-bom` | `0.8.1` |  |
| `cyclonedx-bom-macros` | `0.1.0` |  |
| `data-encoding` | `2.11.1` |  |
| `deadpool` | `0.12.3` |  |
| `deadpool-runtime` | `0.1.4` |  |
| `defmt` | `1.1.0` |  |
| `defmt-macros` | `1.1.0` |  |
| `defmt-parser` | `1.0.0` |  |
| `der` | `0.7.10` |  |
| `der-parser` | `10.0.0` |  |
| `deranged` | `0.5.8` |  |
| `difflib` | `0.4.0` |  |
| `digest` | `0.10.7` |  |
| `digest` | `0.11.3` |  |
| `dirs` | `6.0.0` |  |
| `dirs-sys` | `0.5.0` |  |
| `diskus` | `0.9.0` |  |
| `displaydoc` | `0.2.5` |  |
| `dlv-list` | `0.5.2` |  |
| `dotenvy` | `0.15.7` |  |
| `dunce` | `1.0.5` |  |
| `dyn-clone` | `1.0.20` |  |
| `either` | `1.17.0` |  |
| `encoding_rs` | `0.8.35` |  |
| `encoding_rs_io` | `0.1.8` |  |
| `endi` | `1.1.1` |  |
| `enumflags2` | `0.7.12` |  |
| `equivalent` | `1.0.2` |  |
| `erased-serde` | `0.4.10` |  |
| `errno` | `0.3.14` |  |
| `etcetera` | `0.11.0` |  |
| `event-listener` | `5.4.1` |  |
| `event-listener-strategy` | `0.5.4` |  |
| `fastrand` | `2.5.0` |  |
| `filetime` | `0.2.29` |  |
| `fixedbitset` | `0.5.7` |  |
| `flate2` | `1.1.9` |  |
| `float-cmp` | `0.10.0` |  |
| `fluent-uri` | `0.4.1` |  |
| `fnv` | `1.0.7` |  |
| `foldhash` | `0.1.5` |  |
| `foldhash` | `0.2.0` |  |
| `form_urlencoded` | `1.2.2` |  |
| `fs-err` | `3.3.1` |  |
| `fs-set-times` | `0.20.3` |  |
| `futures` | `0.3.33` |  |
| `futures-channel` | `0.3.33` |  |
| `futures-core` | `0.3.33` |  |
| `futures-executor` | `0.3.33` |  |
| `futures-io` | `0.3.33` |  |
| `futures-lite` | `2.6.1` |  |
| `futures-sink` | `0.3.33` |  |
| `futures-task` | `0.3.33` |  |
| `futures-util` | `0.3.33` |  |
| `generic-array` | `0.14.7` |  |
| `getrandom` | `0.2.16` |  |
| `getrandom` | `0.3.4` |  |
| `getrandom` | `0.4.3` |  |
| `glob` | `0.3.4` |  |
| `globset` | `0.4.20` |  |
| `globwalk` | `0.9.1` |  |
| `goblin` | `0.10.7` |  |
| `h2` | `0.4.15` |  |
| `hashbrown` | `0.14.5` |  |
| `hashbrown` | `0.15.5` |  |
| `hashbrown` | `0.17.1` |  |
| `hex` | `0.4.3` |  |
| `hkdf` | `0.12.4` |  |
| `hmac` | `0.12.1` |  |
| `hmac` | `0.13.0` |  |
| `html-escape` | `0.2.15` |  |
| `http` | `1.5.0` |  |
| `http-body` | `1.0.1` |  |
| `http-body-util` | `0.1.4` |  |
| `http-content-range` | `0.2.4` |  |
| `httparse` | `1.10.1` |  |
| `httpdate` | `1.0.3` |  |
| `hybrid-array` | `0.4.13` |  |
| `hyper` | `1.10.1` |  |
| `hyper-rustls` | `0.27.7` |  |
| `hyper-util` | `0.1.20` |  |
| `icu_collections` | `2.1.1` |  |
| `icu_locale_core` | `2.1.1` |  |
| `icu_normalizer` | `2.1.1` |  |
| `icu_normalizer_data` | `2.1.1` |  |
| `icu_properties` | `2.1.2` |  |
| `icu_properties_data` | `2.1.2` |  |
| `icu_provider` | `2.1.1` |  |
| `idna` | `1.1.0` |  |
| `idna_adapter` | `1.2.1` |  |
| `ignore` | `0.4.33` |  |
| `indexmap` | `2.14.0` |  |
| `indicatif` | `0.18.6` |  |
| `indoc` | `2.0.7` |  |
| `inout` | `0.1.4` |  |
| `insta` | `1.48.0` |  |
| `io-extras` | `0.19.0` |  |
| `io-lifetimes` | `2.0.4` |  |
| `io-lifetimes` | `3.0.1` |  |
| `ipnet` | `2.12.0` |  |
| `iri-string` | `0.7.10` |  |
| `is_ci` | `1.2.0` |  |
| `is_terminal_polyfill` | `1.70.2` |  |
| `itertools` | `0.14.0` |  |
| `itoa` | `1.0.17` |  |
| `jiff` | `0.2.35` |  |
| `jiff-core` | `0.1.0` |  |
| `jobserver` | `0.1.35` |  |
| `lazy_static` | `1.5.0` |  |
| `libc` | `0.2.189` |  |
| `libm` | `0.2.16` |  |
| `linux-raw-sys` | `0.12.1` |  |
| `litemap` | `0.8.1` |  |
| `lock_api` | `0.4.14` |  |
| `log` | `0.4.29` |  |
| `lru-slab` | `0.1.2` |  |
| `mailparse` | `0.16.1` |  |
| `matchers` | `0.2.0` |  |
| `maybe-owned` | `0.3.4` |  |
| `md-5` | `0.11.0` |  |
| `memchr` | `2.8.3` |  |
| `memmap2` | `0.9.10` |  |
| `miette` | `7.6.0` |  |
| `mime` | `0.3.17` |  |
| `mime_guess` | `2.0.5` |  |
| `minimal-lexical` | `0.2.1` |  |
| `miniz_oxide` | `0.8.9` |  |
| `mio` | `1.2.0` |  |
| `munge` | `0.4.7` |  |
| `nix` | `0.31.3` |  |
| `nom` | `7.1.3` |  |
| `normalize-line-endings` | `0.3.0` |  |
| `nu-ansi-term` | `0.50.3` |  |
| `num` | `0.4.3` |  |
| `num-bigint` | `0.4.6` |  |
| `num-bigint-dig` | `0.8.6` |  |
| `num-complex` | `0.4.6` |  |
| `num-conv` | `0.2.0` |  |
| `num-integer` | `0.1.46` |  |
| `num-iter` | `0.1.45` |  |
| `num-rational` | `0.4.2` |  |
| `num-traits` | `0.2.19` |  |
| `num_cpus` | `1.17.0` |  |
| `oid-registry` | `0.8.1` |  |
| `once_cell` | `1.21.4` |  |
| `openssl-probe` | `0.2.1` |  |
| `option-ext` | `0.2.0` |  |
| `ordered-float` | `5.3.0` |  |
| `ordered-multimap` | `0.7.3` |  |
| `ordered-stream` | `0.2.0` |  |
| `os_str_bytes` | `6.6.1` |  |
| `owo-colors` | `4.3.0` |  |
| `papaya` | `0.2.5` |  |
| `parking` | `2.2.1` |  |
| `parking_lot` | `0.12.5` |  |
| `parking_lot_core` | `0.9.12` |  |
| `path-slash` | `0.2.1` |  |
| `pathdiff` | `0.2.3` |  |
| `pbkdf2` | `0.12.2` |  |
| `pem` | `3.0.6` |  |
| `pem-rfc7468` | `0.7.0` |  |
| `percent-encoding` | `2.3.2` |  |
| `pest` | `2.8.6` |  |
| `pest_derive` | `2.8.6` |  |
| `pest_generator` | `2.8.6` |  |
| `pest_meta` | `2.8.6` |  |
| `petgraph` | `0.8.3` |  |
| `pin-project` | `1.1.11` |  |
| `pin-project-lite` | `0.2.17` |  |
| `pkcs1` | `0.7.5` |  |
| `pkcs5` | `0.7.1` |  |
| `pkcs8` | `0.10.2` |  |
| `plain` | `0.2.3` |  |
| `portable-atomic` | `1.13.1` |  |
| `potential_utf` | `0.1.4` |  |
| `powerfmt` | `0.2.0` |  |
| `ppv-lite86` | `0.2.21` |  |
| `predicates` | `3.1.4` |  |
| `predicates-core` | `1.0.10` |  |
| `predicates-tree` | `1.0.13` |  |
| `priority-queue` | `2.7.0` |  |
| `proc-macro-crate` | `3.5.0` |  |
| `proc-macro-error2` | `2.0.1` |  |
| `proc-macro2` | `1.0.107` |  |
| `procfs` | `0.18.0` |  |
| `procfs-core` | `0.18.0` |  |
| `ptr_meta` | `0.3.1` |  |
| `purl` | `0.1.6` |  |
| `quick-xml` | `0.41.0` |  |
| `quinn` | `0.11.9` |  |
| `quinn-proto` | `0.11.15` |  |
| `quinn-udp` | `0.5.15` |  |
| `quote` | `1.0.47` |  |
| `quoted_printable` | `0.5.1` |  |
| `rancor` | `0.1.1` |  |
| `rand` | `0.8.6` |  |
| `rand` | `0.9.4` |  |
| `rand_chacha` | `0.3.1` |  |
| `rand_chacha` | `0.9.0` |  |
| `rand_core` | `0.6.4` |  |
| `rand_core` | `0.9.5` |  |
| `rayon` | `1.12.0` |  |
| `rayon-core` | `1.13.0` |  |
| `ref-cast` | `1.0.26` |  |
| `reflink-copy` | `0.1.30` |  |
| `regex` | `1.13.1` |  |
| `regex-automata` | `0.4.18` |  |
| `regex-syntax` | `0.8.11` |  |
| `rend` | `0.5.3` |  |
| `reqsign` | `0.20.3` |  |
| `reqsign-aws-core` | `3.0.3` |  |
| `reqsign-aws-v4` | `3.1.0` |  |
| `reqsign-azure-storage` | `3.1.2` |  |
| `reqsign-command-execute-tokio` | `3.0.4` |  |
| `reqsign-core` | `3.2.1` |  |
| `reqsign-file-read-tokio` | `3.0.4` |  |
| `reqsign-google` | `3.0.4` |  |
| `reqsign-http-send-reqwest` | `4.0.4` |  |
| `reqwest` | `0.13.4` |  |
| `retry-policies` | `0.5.1` |  |
| `ring` | `0.17.14` |  |
| `rkyv` | `0.8.18` |  |
| `rmp` | `0.8.15` |  |
| `rmp-serde` | `1.3.1` |  |
| `rsa` | `0.9.10` |  |
| `rust-ini` | `0.21.3` |  |
| `rustc-hash` | `2.1.3` |  |
| `rusticata-macros` | `4.1.0` |  |
| `rustix` | `1.1.4` |  |
| `rustix-linux-procfs` | `0.1.1` |  |
| `rustls` | `0.23.43` |  |
| `rustls-native-certs` | `0.8.4` |  |
| `rustls-pki-types` | `1.15.1` |  |
| `rustls-platform-verifier` | `0.7.0` |  |
| `rustls-webpki` | `0.103.13` |  |
| `ryu` | `1.0.23` |  |
| `salsa20` | `0.10.2` |  |
| `same-file` | `1.0.6` |  |
| `schemars` | `1.2.2` |  |
| `scopeguard` | `1.2.0` |  |
| `scroll` | `0.13.0` |  |
| `scrypt` | `0.11.0` |  |
| `seahash` | `4.1.0` |  |
| `secrecy` | `0.10.3` |  |
| `secret-service` | `5.1.0` |  |
| `seize` | `0.5.1` |  |
| `serde` | `1.0.229` |  |
| `serde-untagged` | `0.1.9` |  |
| `serde_core` | `1.0.229` |  |
| `serde_json` | `1.0.151` |  |
| `serde_repr` | `0.1.20` |  |
| `serde_spanned` | `1.1.1` |  |
| `serde_urlencoded` | `0.7.1` |  |
| `sha1` | `0.11.0` |  |
| `sha2` | `0.10.9` |  |
| `sha2` | `0.11.0` |  |
| `sharded-slab` | `0.1.7` |  |
| `shell-escape` | `0.1.5` |  |
| `shellexpand` | `3.1.2` |  |
| `signal-hook-registry` | `1.4.8` |  |
| `signature` | `2.2.0` |  |
| `simd-adler32` | `0.3.8` |  |
| `simdutf8` | `0.1.5` |  |
| `similar` | `2.7.0` |  |
| `similar` | `3.1.2` |  |
| `slab` | `0.4.12` |  |
| `smallvec` | `1.15.2` |  |
| `smawk` | `0.3.2` |  |
| `socket2` | `0.6.3` |  |
| `spdx` | `0.13.5` |  |
| `spin` | `0.9.8` |  |
| `spki` | `0.7.3` |  |
| `stable_deref_trait` | `1.2.1` |  |
| `strip-ansi-escapes` | `0.2.1` |  |
| `strsim` | `0.11.1` |  |
| `strum` | `0.28.0` |  |
| `subtle` | `2.6.1` |  |
| `supports-color` | `3.0.2` |  |
| `supports-hyperlinks` | `3.2.0` |  |
| `supports-unicode` | `3.0.0` |  |
| `syn` | `2.0.118` |  |
| `syn` | `3.0.3` |  |
| `sync_wrapper` | `1.0.2` |  |
| `synstructure` | `0.13.2` |  |
| `tar-codec` | `0.0.14` |  |
| `tar-framing` | `0.0.14` |  |
| `target-lexicon` | `0.13.5` |  |
| `temp-env` | `0.3.6` |  |
| `tempfile` | `3.27.0` |  |
| `terminal_size` | `0.4.4` |  |
| `termtree` | `0.5.1` |  |
| `textwrap` | `0.16.2` |  |
| `thiserror` | `2.0.19` |  |
| `thread_local` | `1.1.9` |  |
| `tikv-jemalloc-sys` | `0.6.1+5.3.0-1-ge13ca993e8ccb9ba9847cc330696e02839f328f7` |  |
| `tikv-jemallocator` | `0.6.1` |  |
| `time` | `0.3.47` |  |
| `time-core` | `0.1.8` |  |
| `tinystr` | `0.8.2` |  |
| `tinyvec` | `1.11.0` |  |
| `tinyvec_macros` | `0.1.1` |  |
| `tokio` | `1.53.1` |  |
| `tokio-rustls` | `0.26.4` |  |
| `tokio-stream` | `0.1.19` |  |
| `tokio-util` | `0.7.19` |  |
| `toml` | `1.1.3+spec-1.1.0` |  |
| `toml_datetime` | `1.1.1+spec-1.1.0` |  |
| `toml_edit` | `0.25.13+spec-1.1.0` |  |
| `toml_parser` | `1.1.2+spec-1.1.0` |  |
| `toml_writer` | `1.1.2+spec-1.1.0` |  |
| `tower` | `0.5.3` |  |
| `tower-http` | `0.6.8` |  |
| `tower-layer` | `0.3.3` |  |
| `tower-service` | `0.3.3` |  |
| `tracing` | `0.1.44` |  |
| `tracing-attributes` | `0.1.31` |  |
| `tracing-core` | `0.1.36` |  |
| `tracing-log` | `0.2.0` |  |
| `tracing-subscriber` | `0.3.23` |  |
| `tracing-tree` | `0.4.1` |  |
| `try-lock` | `0.2.5` |  |
| `typeid` | `1.0.3` |  |
| `typenum` | `1.20.1` |  |
| `ucd-trie` | `0.1.7` |  |
| `unicase` | `2.9.0` |  |
| `unicode-ident` | `1.0.24` |  |
| `unicode-linebreak` | `0.1.5` |  |
| `unicode-width` | `0.1.14` |  |
| `unicode-width` | `0.2.2` |  |
| `unit-prefix` | `0.5.2` |  |
| `unscanny` | `0.1.0` |  |
| `untrusted` | `0.9.0` |  |
| `url` | `2.5.8` |  |
| `utf8_iter` | `1.0.4` |  |
| `utf8parse` | `0.2.2` |  |
| `uuid` | `1.24.0` |  |
| `uv` | `0.12.13` |  |
| `uv-audit` | `0.0.80` |  |
| `uv-auth` | `0.0.80` |  |
| `uv-bin-install` | `0.0.80` |  |
| `uv-build-backend` | `0.0.80` |  |
| `uv-build-frontend` | `0.0.80` |  |
| `uv-cache` | `0.0.80` |  |
| `uv-cache-info` | `0.0.80` |  |
| `uv-cache-key` | `0.0.80` |  |
| `uv-cli` | `0.0.80` |  |
| `uv-client` | `0.0.80` |  |
| `uv-configuration` | `0.0.80` |  |
| `uv-console` | `0.0.80` |  |
| `uv-dirs` | `0.0.80` |  |
| `uv-dispatch` | `0.0.80` |  |
| `uv-distribution` | `0.0.80` |  |
| `uv-distribution-filename` | `0.0.80` |  |
| `uv-distribution-types` | `0.0.80` |  |
| `uv-errors` | `0.0.80` |  |
| `uv-extract` | `0.0.80` |  |
| `uv-fastid` | `0.0.80` |  |
| `uv-flags` | `0.0.80` |  |
| `uv-fs` | `0.0.80` |  |
| `uv-git` | `0.0.80` |  |
| `uv-git-types` | `0.0.80` |  |
| `uv-globfilter` | `0.0.80` |  |
| `uv-install-wheel` | `0.0.80` |  |
| `uv-installer` | `0.0.80` |  |
| `uv-keyring` | `0.0.80` |  |
| `uv-logging` | `0.0.80` |  |
| `uv-metadata` | `0.0.80` |  |
| `uv-netrc` | `0.0.80` |  |
| `uv-normalize` | `0.0.80` |  |
| `uv-once-map` | `0.0.80` |  |
| `uv-options-metadata` | `0.0.80` |  |
| `uv-pep440` | `0.0.80` |  |
| `uv-pep508` | `0.0.80` |  |
| `uv-performance-memory-allocator` | `0.0.80` |  |
| `uv-platform` | `0.0.80` |  |
| `uv-platform-tags` | `0.0.80` |  |
| `uv-preview` | `0.0.80` |  |
| `uv-publish` | `0.0.80` |  |
| `uv-pypi-types` | `0.0.80` |  |
| `uv-python` | `0.0.80` |  |
| `uv-redacted` | `0.0.80` |  |
| `uv-requirements` | `0.0.80` |  |
| `uv-requirements-txt` | `0.0.80` |  |
| `uv-resolver` | `0.0.80` |  |
| `uv-scripts` | `0.0.80` |  |
| `uv-settings` | `0.0.80` |  |
| `uv-shell` | `0.0.80` |  |
| `uv-small-str` | `0.0.80` |  |
| `uv-state` | `0.0.80` |  |
| `uv-static` | `0.0.80` |  |
| `uv-test` | `0.0.80` |  |
| `uv-toml` | `0.0.80` |  |
| `uv-tool` | `0.0.80` |  |
| `uv-torch` | `0.0.80` |  |
| `uv-trampoline-builder` | `0.0.80` |  |
| `uv-types` | `0.0.80` |  |
| `uv-unix` | `0.0.80` |  |
| `uv-version` | `0.12.13` |  |
| `uv-virtualenv` | `0.0.80` |  |
| `uv-warnings` | `0.0.80` |  |
| `uv-workspace` | `0.0.80` |  |
| `vte` | `0.14.1` |  |
| `wait-timeout` | `0.2.1` |  |
| `walkdir` | `2.5.0` |  |
| `want` | `0.3.1` |  |
| `webpki-root-certs` | `1.0.9` |  |
| `which` | `8.0.5` |  |
| `winnow` | `1.0.3` |  |
| `wiremock` | `0.6.5` |  |
| `writeable` | `0.6.2` |  |
| `x509-parser` | `0.18.1` |  |
| `xattr` | `1.6.1` |  |
| `xml-rs` | `0.8.28` |  |
| `yoke` | `0.8.1` |  |
| `yoke-derive` | `0.8.1` |  |
| `zbus` | `5.15.0` |  |
| `zbus_macros` | `5.15.0` |  |
| `zbus_names` | `4.3.2` |  |
| `zerocopy` | `0.8.56` |  |
| `zerocopy-derive` | `0.8.56` |  |
| `zerofrom` | `0.1.6` |  |
| `zerofrom-derive` | `0.1.6` |  |
| `zeroize` | `1.9.0` |  |
| `zerotrie` | `0.2.3` |  |
| `zerovec` | `0.11.5` |  |
| `zerovec-derive` | `0.11.2` |  |
| `zlib-rs` | `0.6.3` |  |
| `zmij` | `1.0.21` |  |
| `zstd` | `0.13.3` |  |
| `zstd-safe` | `7.2.4` |  |
| `zstd-sys` | `2.0.16+zstd.1.5.7` |  |
| `zvariant` | `5.11.0` |  |
| `zvariant_derive` | `5.11.0` |  |
| `zvariant_utils` | `3.3.1` |  |

## Other (3)

| Package | Version | License |
| --- | --- | --- |
| `debian` | `13.6` |  |
| `python` | `3.12.14` |  |
| `Simple Launcher` | `1.1.0.14` |  |

_Generated by `scripts/sbom_page.py` from radd-0.36.1-image.cdx.json, radd-0.36.1-web.cdx.json._

---
*Mirrored from [project.radd-hq.com](https://project.radd-hq.com) on 2026-09-12. Documentation is written there; this copy is regenerated by `scripts/publish_wiki.py` and hand edits do not survive it.*
