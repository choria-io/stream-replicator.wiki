The Choria project has it's own yum repositories where we post RPMs for this project.

Today only nightly builds are done, once fully released regular builds will be uploaded also.

## Docker

Once released docker containers will be found in [choria/stream-replicator](https://hub.docker.com/r/choria/stream-replicator)

## Release Repository

Create a yum repository with this configuration in `/etc/yum.repos.d/choria_release.repo`:

```
[choria_release]
name=Choria Orchestrator Releases
mirrorlist=http://mirrorlists.choria.io/yum/release/el/$releasever/$basearch.txt
enabled=True
gpgcheck=True
repo_gpgcheck=True
gpgkey=https://choria.io/RELEASE-GPG-KEY
metadata_expire=300
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
sslverify=True
```

## Nightly Repository

Create a yum repository with this configuration in `/etc/yum.repos.d/choria_nightly.repo`:

```
[choria_nightly]
name=Choria Orchestrator Nightly
mirrorlist=http://mirrorlists.choria.io/yum/nightly/el/$releasever/$basearch.txt
enabled=True
gpgcheck=True
repo_gpgcheck=True
gpgkey=https://choria.io/NIGHTLY-GPG-KEY
metadata_expire=300
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
sslverify=True
```

We publish nightly releases for EL7 and EL8 for the intel 64bit architecture only.  Nightly packages are named like `stream-replicator-0.99.0.20220315-1.el7.x86_64.rpm`, where the date is the last field in the version and the only part that changes.
