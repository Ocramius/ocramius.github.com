---
layout: post
title: An Identity Provider with Nixos and Nix Flakes
category: Blog
tags: [ "nixos", "identity-provider", "idp", "kanidm", "ssl", "oidc" ]
year: 2026
month: 12
day: 6
published: true
summary: "A Nix flake for a small OIDC IdP"
description: A NixOS-based self-contained OIDC IdP with secret management, backups, SSL and Dynamic DNS, ready to deploy
---

<p>
    This post documents my progress in configuring a self-managed identity provider that I can rely upon for handling
    internal services that are used in my own company, my home lab, and my family's daily routines. 
</p>

<h3>Why my own Identity Provider?</h3>

<p>
    The aim that I have is simple: password-based authentication must become a niche, and all individuals interacting with my
    home lab should authenticate with strong credentials, ideally <a href="https://en.wikipedia.org/wiki/WebAuthn">WebAuthn</a>
    <a href="https://www.w3.org/TR/webauthn-1/"><sup>(w3c)</sup></a>, with phyisical/hardware keys.
</p>

<p>
    For most people, an external Identity Provider (<abbr title="identity provider">IdP</abbr>) like GitHub, Gitlab,
    Google, etc.), which can already provide such guarantees, is sufficient. 
</p>

<p>
    In my case, I needed something that can operate even when everything else is offline, and only my core network
    is running.
</p>

<h3>Technology choice</h3>

<p>
    Some self-imposed requirements:
</p>

<ul>
    <li><b>Immutable deployments</b>: the system must move with what's committed to a repository</li>
    <li><b>Reproducibility</b>: if I need to scrap everything, and restart from scratch, I must be able to replicate the resulting system</li>
    <li><b>Minimal mutable state</b>: the system must have as little moving configuration as possible</li>
    <li><b>Minimal exposed network ports</b>: this system is security-sensitive, and should not do more than being an <abbr title="identity provider">IdP</abbr></li>
    <li>
        <b>Use tools built with secure languages</b>:
        I am myself a (mainly) PHP expect, and I still prefer (for my own security) running tools that cannot execute dynamic code at runtime
    </li>
</ul>

<p>
    After much searching and asking around, I found <a href="https://kanidm.com/">Kanidm</a> to be the perfect candidate
    for my needs:
</p>

<ul>
    <li>Small, ~59Mb self-contained binary</li>
    <li>Quick, very lightweight, runs on almost any hardware</li>
    <li>Keeps a single DB file for storage</li>
    <li>Comes with plenty of <a href="https://mynixos.com/search?q=kanidm">Nixpkgs service parameters</a></li>
    <li>Built in Rust <sub>yes, I know this is cliché, but that means that the RCE surface is much smaller</sub></li>
    <li>Competent maintainers</li>
    <li><b>Is not slop</b></li>
    <li>Does not (need to) support every use-case</li>
</ul>

<p>
    Also, Kanidm uses almost no system dependencies, which, in my own opinion, is a big bonus:
</p>

~~~console
nix-shell -p kanidm
ldd $(which kanidmd)
	linux-vdso.so.1 (0x00007c25a5766000)
	libc.so.6 => /nix/store/r3hvhzl5fxhrgn0rfy5g7rda17702pj4-glibc-2.44-57/lib/libc.so.6 (0x00007c25a23ad000)
	/nix/store/r3hvhzl5fxhrgn0rfy5g7rda17702pj4-glibc-2.44-57/lib/ld-linux-x86-64.so.2 => /nix/store/r3hvhzl5fxhrgn0rfy5g7rda17702pj4-glibc-2.44-57/lib64/ld-linux-x86-64.so.2 (0x00007c25a5768000)
	libcrypto-awslc.so.1 => /nix/store/57mlpv4xradz30hx6g0wplma1qznb816-aws-lc-5.12.0/lib/libcrypto-awslc.so.1 (0x00007c25a1f76000)
	libsqlite3.so => /nix/store/da0jhl7dj82flrp9wld11jp3pvs9raxa-sqlite-3.54.0/lib/libsqlite3.so (0x00007c25a1dc0000)
	libgcc_s.so.1 => /nix/store/myhwfdgqm39yms5clinafii9i1nmq43h-gcc-16.2.0-lib/lib/libgcc_s.so.1 (0x00007c25a1d90000)
	libm.so.6 => /nix/store/r3hvhzl5fxhrgn0rfy5g7rda17702pj4-glibc-2.44-57/lib/libm.so.6 (0x00007c25a1c6f000)
	libz.so.1 => /nix/store/kp68n1q6r8lzpf5mxjmfasn3zq2pql4x-zlib-1.3.2/lib/libz.so.1 (0x00007c25a1c50000)
~~~

<p>
    Possible alternatives were systems like Keycloak and Authentik, which are cool, but also massive in scope,
    runtime configuration and attack surface, either due to misconfiguration, or sheer number of software components
    that they include.
</p>

<p>
    For example, Keycloak already requires quick upgrades when security issues like
    <a href="https://nvd.nist.gov/vuln/detail/cve-2026-114938">CVE-2026-114938</a> arise: I don't want to
    deal with such stress, and I believe that runtime minimalism is a good choice to mitigate that.
</p>

<h3>
    Setting up a NixOS flake
</h3>

<p>
    Disclaimer: I am extracting this information off a <a href="https://nixos.wiki/wiki/flakes">Nix Flake</a> that
    covers my entire VPC setup. You are supposed to <strong>read and understand</strong> what I'm writing here,
    rather than copy-pasting it: you are supposed to learn and challenge this blogpost with your own reasoning.
</p>

<p>
    We start by setting up the flake boundaries. We will rely on 3 external projects, and no other direct
    software dependencies will be declared from here on.
</p>

~~~nix
# ./flake.nix
{
  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs?ref=nixos-unstable";
    sops-nix = {
      url = "github:Mic92/sops-nix";
      inputs.nixpkgs.follows = "nixpkgs";
    };
    disko = {
      url = "github:nix-community/disko";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        # we will mostly work here, from now on
      ];
    };
  };
}
~~~

<p>
    We also provide a minimal <code>configuration.nix</code>, which in my case is designed to be
    Proxmox (<a href="https://pve.proxmox.com/wiki/OVMF/UEFI_Boot_Entries">OVMF UEFI</a>) -friendly.
</p>

~~~nix
# ./machines/identity-provider/configuration.nix
{ config, lib, ... }:
{
  boot.initrd.availableKernelModules = [ "uhci_hcd" "ehci_pci" "ahci" "virtio_pci" "virtio_scsi" "sd_mod" "sr_mod" ];
  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;
  nixpkgs.hostPlatform = lib.mkDefault "x86_64-linux";
  time.timeZone = "Europe/Rome"; # pick your own

  networking = {
    hostName = "identity-provider";
    hostId = builtins.substring 0 8 (
      builtins.hashString "sha256" config.networking.hostName
    );
    useDHCP = lib.mkDefault true;
    networkmanager.enable = true;
  };

  system.stateVersion = "26.11"; # As usual, don't change when applying a new configuration to a running Nix system
}
~~~

<p>
    This gives us a running machine, which we can boot into via <a href="https://www.qemu.org/">QEMU</a>:
</p>

~~~shell
nix build .#nixosConfigurations.identity-provider.config.system.build.vm
./result/bin/run-identity-provider-vm
~~~

<p>
    Run the above locally, whenever you need to check the results of your current iteration.
</p>

<h3>Non-functional requirements</h3>

<p>
    We now need to add a bunch of things that might seem boring, but are necessary for a real production system:
    these steps are inherently part of maintaining a minimal Linux system with secrets and mutable state.
</p>

<h4>Disk definitions</h4>

<p>
    The machine will have 2 disks attached: one for the main filesystem, which can be nuked from orbit, and one
    with its <a href="https://github.com/FiloSottile/age/tree/27282b6f4feedd127d810e21e119d1ca61fcbadb">AGE</a>
    secret key, used for accessing its
    <a href="https://github.com/getsops/sops/tree/e122fc94e6ff8ba1c121d4beaacfaf8f941adea3">SOPS secrets</a>.
</p>

<p>
    We use <a href="https://github.com/nix-community/disko/tree/b4b178f363e2e301a6137d734414b1c0182690aa">Disko</a> to
    set up the system: it will format and install the final fileystem for us.
</p>

~~~nix
# ./machines/identity-provider/disko-devices.nix
{
  disko.devices = {
    disk = {
      main = {
        device = "/dev/sda";
        type = "disk";
        content = {
          type = "gpt";
          partitions = {
            ESP = {
              type = "EF00";
              size = "500M";
              content = {
                type = "filesystem";
                format = "vfat";
                mountpoint = "/boot";
                mountOptions = [ "umask=0077" ];
              };
            };

            root = {
              size = "100%";
              content = {
                type = "filesystem";
                format = "ext4";
                mountpoint = "/";
              };
            };
          };
        };
      };

      secret-keys = {
        device = "/dev/sdb";
        type = "disk";
        content = {
          type = "gpt";
          partitions = {
            root = {
              size = "100%";
              content = {
                type = "filesystem";
                format = "ext4";
                mountpoint = "/secret-keys";
              };
            };
          };
        };
      };
    };
  };
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
+        ./machines/identity-provider/disko-devices.nix
+        disko.nixosModules.disko
      ];
    };
  };
~~~

<h4>Secrets</h4>

<p>
    We use <a href="https://github.com/Mic92/sops-nix/tree/d797e27c9d03344ffafabb8552549441517b04df">sops-nix</a> to set
    up some basic secret management. We will mostly need secrets to handle:
</p>

<ul>
    <li>Dynamic DNS - because you need to log into whichever provider hosts your DNS</li>
    <li>Let's Encrypt DNS challenge - again, because you need to log into whichever provider hosts your DNS</li>
    <li>Backup encryption and storage location access</li>
</ul>

~~~nix
# ./machines/identity-provider/secrets.nix
{ ... }:
{
  sops.defaultSopsFile = ./secrets/identity-provider.json;
  sops.age.keyFile = "/mnt/secret-keys/identity-provider-key.txt";

  # The machine will generate its own key as soon as it cannot find one
  sops.age.generateKey = true;

  # The `/secret-keys` volume (mounted by Disko) must exist, before the SOPS SystemD targets can operate
  fileSystems."/secret-keys".neededForBoot = true;
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
+        ./machines/identity-provider/secrets.nix
+        sops-nix.nixosModules.sops
      ];
    };
  };
~~~

~~~yaml
# .sops.yaml
keys:
  # `&` and `*` are just YAML shenanigans to reference values around the file
  - &me your-personal-gpg-key-id-or-your-age-key-here
  #- &identity-provider TODO - this key can be filled once the public key is known
creation_rules:
  - path_regex: machines/identity-provider/secrets/identity-provider\.json$
    key_groups:
      - age:
          - *me
          # - *identity-provider TODO - this key can be filled once the public key is known
~~~

<p>
    You can now edit the secrets:
</p>

~~~shell
nix-shell -p sops # please use a pinned version of sops :-)
sops machines/identity-provider/secrets/identity-provider.json # now edit your secrets JSON file
~~~

<h4>SSH access</h4>

<p>
    To manage this new host, we must make it accessible: <a href="https://wiki.nixos.org/wiki/SSH">SSH</a>
    is the obvious choice, and whether you expose it to the internet depends on your own network configuration:
</p>

~~~nix
# ./machines/identity-provider/ssh.nix
{ config, ... }:
{
  # Block+log repeated login attempts
  services.fail2ban.enable = true;

  # Yes, we do indeed allow root to log in.
  # If you don't have a public SSH key, you should research that topic first!
  users.users.root.openssh.authorizedKeys.keys = "<contents of your SSH public key here>";

  services.openssh = {
    enable = true;

    settings = {
      PasswordAuthentication       = false;
      KbdInteractiveAuthentication = false;
      PermitRootLogin              = "yes";
      AllowUsers                   = [
        config.users.users.root.name
      ];
    };
  };
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
        ./machines/identity-provider/secrets.nix
        sops-nix.nixosModules.sops
+        ./machines/identity-provider/ssh.nix
      ];
    };
  };
~~~

<p>
    With this SSH login, it is possible to upgrade the machine remotely, once it is running and reachable:
</p>

~~~shell
nixos-rebuild switch --flake .#identity-provider --target-host=root@<IP-OF-YOUR-MACHINE>
~~~

<h3>Backups</h3>

<p>
    You should have a backup plan <strong>before</strong> you go live with a critical service.
</p>

<p>
    We use <a href="https://github.com/restic/restic/tree/f6b8187e1065245e3fb86c652e5aae0cb7880dde">Restic</a> for that,
    as it supports a wide number of backup targets, and Nixpkgs comes with many
    <a href="https://wiki.nixos.org/wiki/Restic">service definitions for it</a>:
</p>

~~~nix
# ./machines/identity-provider/backups.nix
{ config, ... }:
{
  # Where do we want to backup? Yes, that is also a secret.
  sops.secrets.backup-location = {
    owner = config.users.users.kanidm.name;
  };
  sops.secrets.backup-encryption-password = {
    owner = config.users.users.kanidm.name;
  };
  # Contains variables like `AWS_ACCESS_KEY_ID=...`, if you use an S3-compatible API for backups
  sops.secrets.backup-environmentFile = {
    owner = config.users.users.kanidm.name;
  };
  
  services.restic.backups.identity-provider = {
    user = config.users.users.kanidm.name;
    passwordFile    = config.sops.secrets.backup-encryption-password.path;
    repositoryFile  = config.sops.secrets.backup-location.path;
    environmentFile = config.sops.secrets.backup-environmentFile.path;
    
    paths = [
      # We will come back to this later
    ];

    timerConfig   = {
      OnCalendar         = "00:05";
      Persistent         = true;
      RandomizedDelaySec = "5h";
    };

    pruneOpts = [
      "--keep-daily 7"
      "--keep-weekly 5"
      "--keep-monthly 12"
      "--keep-yearly 75"
    ];

    checkOpts = [
      "--with-cache" # just to make checks faster
    ];
  }; 

  # Note: you should add a second backup location too!
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
        ./machines/identity-provider/secrets.nix
        sops-nix.nixosModules.sops
        ./machines/identity-provider/ssh.nix
+        #./machines/identity-provider/backups.nix # leave this commented, until user `kanidm` is added to our setup
      ];
    };
  };
~~~

<p>
    Now add <code>backup-location</code>, <code>backup-encryption-password</code> and <code>backup-environmentFile</code> to your secrets:
</p>

~~~shell
sops machines/identity-provider/secrets/identity-provider.json
~~~

<h3>Making the system reachable</h3>

<p>
    Our identity provider of choice (Kanidm) requires valid private SSL certificates to run: we will therefore
    expand our system so it advertises its own public IP, and obtains SSL certificates via
    the <a href="https://letsencrypt.org/docs/challenge-types/#dns-01-challenge">DNS channenge</a> mechanism.
</p>

<h4>Dynamic DNS</h4>

<p>
    This step assumes that you own a domain name somewhere (any subdomain suffices), and that you use a DNS provider that is
    <a href="https://github.com/qdm12/ddns-updater/tree/55141e5f01a5708404cbef01b18fd59d807ae111/docs">compatible with ddns-updater</a>.
</p>

~~~nix
# ./machines/identity-provider/dynamic-dns.nix
{ config, ... }:
{
  users.groups.ddns-updater = {};
  users.users.ddns-updater = {
    isSystemUser = true;
    group = config.users.groups.ddns-updater.name;
  };

  sops.secrets.ddns-updater-configFile = {
    owner = config.users.users.ddns-updater.name;
  };

  services.ddns-updater = {
    enable = true;
    environment = {
      SERVER_ENABLED="no";
      CONFIG_FILEPATH = config.sops.secrets.ddns-updater-configFile.path;
      PERIOD = "5m";
    };
  };

  systemd.services.ddns-updater.serviceConfig.User = config.users.users.ddns-updater.name;
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
        ./machines/identity-provider/secrets.nix
        sops-nix.nixosModules.sops
        ./machines/identity-provider/ssh.nix
        #./machines/identity-provider/backups.nix # leave this commented, until user `kanidm` is added to our setup
+        ./machines/identity-provider/dynamic-dns.nix
      ];
    };
  };
~~~

<p>
    You will need to add the <code>ddns-updater-configFile</code> secret via <code>sops</code>:
</p>

~~~shell
sops machines/identity-provider/secrets/identity-provider.json
~~~

~~~json
{
  "...": "...",
  "ddns-updater-configFile": "{\"settings\":[{\"provider\":\"foo\",\"...\":\"...\"}]}"
}
~~~

<p>
    On the running VM, you can inspect this with:
</p>

~~~shell
systemctl status ddns-updater.service
journalctl -u ddns-updater.service
~~~

<h4>SSL certificates</h4>

<p>
    Luckily, retrieving SSL certificates became much easier, over the last decade: Let's Encrypt
    does the heavy lifting for us.
</p>

<p>
    Please remember to respect Let's Encrypt API rate limits though, or
    you will (rightfully) be throttled, if your process fails, and you retry too often.
</p>

<p>
    The <a href="https://wiki.nixos.org/wiki/ACME">Nixpkgs ACME integration</a> is based on
    <a href="https://github.com/go-acme/lego/tree/fda75a1b5c2645022f45f9657d915ad82bec9364">lego</a>,
    which supports a number of DNS challenge providers:
</p>

~~~nix
# ./machines/identity-provider/ssl-certificates.nix
{ config, ... }:
{
  sops.secrets.acme-environmentFile = {
    owner = config.users.users.acme.name;
  };

  security.acme = {
    acceptTerms = true;
    defaults.email = "your-real-email+acme@example.com";
    certs."real.identity-provider.tld" = {
      domain = "real.identity-provider.tld";
      dnsProvider = "..."; # pick one
      environmentFile = config.sops.secrets.acme-environmentFile.path;
      reloadServices = [
        # "kanidm.service" TODO uncomment once Kanidm is installed
      ];
    };
  };
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
        ./machines/identity-provider/secrets.nix
        sops-nix.nixosModules.sops
        ./machines/identity-provider/ssh.nix
        #./machines/identity-provider/backups.nix # leave this commented, until user `kanidm` is added to our setup
        ./machines/identity-provider/dynamic-dns.nix
+        ./machines/identity-provider/ssl-certificates.nix
      ];
    };
  };
~~~

<p>
    Now add <code>acme-environmentFile</code> environment values as
    <a href="https://go-acme.github.io/lego/dns/index.html">documented by lego</a>:
</p>

~~~shell
sops machines/identity-provider/secrets/identity-provider.json
~~~

<p>
    On the running VM, you can inspect this with:
</p>

~~~shell
systemctl status acme-*.service
journalctl -u acme-*.service
~~~

<h3>Installing Kanidm</h3>

<p>
    The Kanidm service can finally use the SSL certificates provided by lego.
</p>

<p>
    The configuration is quite small: I just provided examples on how to configure
    an OAuth2 client, with a user enabled to access it.
</p>

~~~nix
# ./machines/identity-provider/kanidm.nix
{ config, pkgs, ... }: {
  users.groups.kanidm = {};
  users.users.kanidm = {
    isSystemUser = true;
    group = config.users.groups.kanidm.name;
    extraGroups = [
      # permit access to SSL certificates
      config.users.groups.acme.name
    ];
  };

  sops.secrets.kanidm-adminPasswordFile = {
    owner = config.users.users.kanidm.name;
  };
  sops.secrets.kanidm-idmAdminPasswordFile = {
    owner = config.users.users.kanidm.name;
  };

  networking.firewall = {
    enable = true;
    allowedTCPPorts = [ 443 ];
  };

  services.kanidm = {
    package = pkgs.kanidm_1_12.withSecretProvisioning;

    # needed to run `kanidm` CLI commands
    client = {
      enable = true;

      # points the `kanidm` CLI command at this system
      settings.uri = config.services.kanidm.server.settings.origin;
    };

    server = let
      certificateDirectory = config.security.acme.certs."real.identity-provider.tld".directory;
    in {
      enable = true;
      settings = {
        version     = "2";
        bindaddress = "[::]:443";
        domain      = domain;
        origin      = "https://real.identity-provider.tld";
        tls_chain   = "${certificateDirectory}/fullchain.pem";
        tls_key     = "${certificateDirectory}/key.pem";
      };
    };
    
    provision = {
      enable = true;
      adminPasswordFile = config.sops.secrets.kanidm-adminPasswordFile.path;
      idmAdminPasswordFile = config.sops.secrets.kanidm-idmAdminPasswordFile.path;

      # note: only provision persons that are fine with their account being tracked forever, in GIT history: don't ignore GDPR.
      persons = {
        ocramius = {
          present = true;
          displayName = "ocramius";
          legalName = "Marco Pivetta";
          mailAddresses = ["me@example.com"];
        };
      };

      groups = {
        home-users = {
          present = true;
          members = [
            "ocramius"
          ];
        };
      };
      
      systems.oauth2 = {
        home = {
          present = true;
          displayName = "some-internal-system";
          originUrl = "https://some-internal-system.tld/";
          originLanding = "https://some-internal-system.tld/";
          scopeMaps = {
            home-users = [
              "openid"
              "email"
              "profile"
              "groups"
            ];
          };
        };
      };
    };
  };
}
~~~

~~~diff
# ./flake.nix
  outputs = { self, nixpkgs, disko, sops-nix, ... }: {
    nixosConfigurations.identity-provider = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux"; # adapt, if needed - I'm too lazy to work with multi-arch, for now
      modules = [
        ./machines/identity-provider/configuration.nix
        ./machines/identity-provider/disko-devices.nix
        disko.nixosModules.disko
        ./machines/identity-provider/secrets.nix
        sops-nix.nixosModules.sops
        ./machines/identity-provider/ssh.nix
-        #./machines/identity-provider/backups.nix # leave this commented, until user `kanidm` is added to our setup
+        ./machines/identity-provider/backups.nix
        ./machines/identity-provider/dynamic-dns.nix
        ./machines/identity-provider/ssl-certificates.nix
+        ./machines/identity-provider/kanidm.nix
      ];
    };
  };
~~~

~~~diff
# ./machines/identity-provider/ssl-certificates.nix
...
  security.acme = {
    certs."real.identity-provider.tld" = {
      reloadServices = [
-        # "kanidm.service" TODO uncomment once Kanidm is installed
+        "kanidm.service"
      ];
~~~

~~~diff
# ./machines/identity-provider/backups.nix
...    
    paths = [
-      # We will come back to this later
+      config.services.kanidm.server.settings.db_path
+      config.security.acme.certs."real.identity-provider.tld".directory
    ];
~~~

<h3>Bringing the machine live</h3>

<p>
    At this point, the system is ready to go live. I personally use Proxmox to
    run my systems, but you can pick any machine that has two disks, and you
    feel 100% sure you can format. You are encouraged to provision this with
    Terraform, <a href="https://opentofu.org/">OpenTofu</a> or equivalent (or better) tooling.
</p>

<p>
    I usually boot off a NixOS image that has my SSH key in <code>/root/.ssh/allowed_keys</code>:
</p>

<p>
    <img
        src="../../img/posts/2026-12-06-a-self-contained-identity-provider-with-nixos/proxmox-create-vm-select-iso.png"
        alt="Proxmox screen showing installation ISO selection - I use my own ISO here, where the SSH public key and SSHD are baked in"
    >
</p>

<p>
    Remember to use UEFI:
</p>

<p>
    <img
        src="../../img/posts/2026-12-06-a-self-contained-identity-provider-with-nixos/proxmox-uefi-bios-selection.png"
        alt="Proxmox screen showing BIOS selection - you will need to use UEFI"
    >
</p>

<p>
    Also remember to add the second disk: you should treat this specific disk with much care.
</p>

<p>
    <img
        src="../../img/posts/2026-12-06-a-self-contained-identity-provider-with-nixos/proxmox-add-second-disk-for-age-sops-private-key.png"
        alt="A second SCSI disk is needed - it will host your AGE private key"
    >
</p>

<p>
    We can now boot the VM, and provision its system:
</p>

~~~shell
nix run github:nix-community/nixos-anywhere -- --flake .#identity-provider --target-host root@$THE_PUBLIC_IP
~~~

<p>
    Note that you may need more RAM at first boot: <code>nixos-anywhere</code> copies a lot of stuff to the
    disk before formatting + installing, and if your disk is using <code>TMPFS</code>, Linux will just run
    run the OOM killer.
</p>

<h3>Provisioning secrets</h3>

<p>
    Your machine is live, but it has not provisioned secrets, and Kanidm should have failed to start properly.
</p>

<p>
    Let's extract the public AGE key:
</p>

~~~shell
ssh root@$THE_PUBLIC_IP -c "cat /mnt/secret-keys/identity-provider-key.txt | head -n2"
~~~

<p>
    We now add it to our <code>.sops.yaml</code>:
</p>

~~~diff
# .sops.yaml
keys:
  # Note: `&` and `*` are just YAML shenanigans to reference values around the file
  - &me your-personal-gpg-key-id-or-your-age-key-here
-  #- &identity-provider TODO - this key can be filled once the public key is known
+  - &identity-provider age175rfmuc9nhueyy96tw7y5f9efdfmtg0p243m3ydgq9eq3jtecceq5gfajq
creation_rules:
  - path_regex: machines/identity-provider/secrets/identity-provider\.json$
    key_groups:
      - age:
          - *me
-          # - *identity-provider TODO - this key can be filled once the public key is known
+          - *identity-provider
~~~

<p>
    Finally, re-encrypt secrets, and provision the machine:
</p>

~~~shell
sops updatekeys machines/identity-provider/secrets/identity-provider.json
nixos-rebuild switch --flake .#identity-provider --target-host root@$THE_PUBLIC_IP
~~~

<p>
    That's it: your identity provider should be live, and with valid SSL certificates!
</p>

<p>
    <img
        src="../../img/posts/2026-12-06-a-self-contained-identity-provider-with-nixos/kanidm-running.png"
        alt="Kanidm should be running and reachable"
    >
</p>

<h3>Logging in for the first time</h3>

<p>
    The non-declarative part of this setup are the actual user credentials.
</p>

<p>
    Let's use <code>kanidmd</code> to recover those credentials:
</p>

~~~shell
root@$THE_PUBLIC_IP
kanidmd recover-account ocramius
~~~

<p>
    You can now log in via password from the web UI!
</p>

<p>
    Please remember that you should now use a Passkey / WebAuthn to harden your account,
    and the password should be removed.
</p>

<h3>Setting up OAuth2</h3>

<p>
    Let's configure a test OIDC flow: go to the <a href="https://www.openidconnect.net/">OpenID Connect Playground</a>.
</p>

~~~shell
kanidmd recover-account idm_admin
kanidm login --name idm_admin # the password was printed by the above command

# register the OpenID Connect Playground test client/system
kanidm system oauth2 create testing testing-oidc https://www.openidconnect.net/
kanidm system oauth2 add-redirect-url testing https://openidconnect.net/api/callback
kanidm system oauth2 show-basic-secret testing # grab the output
kanidm system oauth2 warning-insecure-client-disable-pkce testing # needed for the playground - question it for production use

# allow the `testing-oidc-users` user group to use the OAuth2 client/system
kanidm group create testing-oidc-users
kanidm group add-members testing-oidc-users ocramius
kanidm system oauth2 create-scope-map testing testing-oidc-users openid email profile groups

kanidmd disable-account idm_admin # remember: no active passwords!
~~~

<p>
    On <a href="https://www.openidconnect.net/">the playground</a>, you can now enter the OIDC
    discovery URL, which should be <code>https://real.identity-provider.tld/oauth2/openid/testing/.well-known/openid-configuration</code>.
</p>
<p>
    If you start the flow, you should now see:
</p>

<p>
    <img
        src="../../img/posts/2026-12-06-a-self-contained-identity-provider-with-nixos/oidc-flow-kanidm-asking-for-claims.png"
        alt="Kanidm should be running and reachable"
    >
</p>

<p>
    Success! You have a working OIDC IdP deployed!
</p>

<h3>Keeping it up-to-date</h3>

<p>
    Like any production payload, regular upgrades are absolutely necessary.
    To upgrade your system:
</p>

~~~shell
nix flake update
nixos-rebuild switch --flake .#identity-provider --target-host root@$THE_PUBLIC_IP
~~~

<p>
    I have own runners that do this for me: you should have a regular task doing it too.
</p>

<h3>Conclusions</h3>

<p>
    This post was mostly an attempt of showing how an entire declarative environment can be deployed, from
    zero lines of code to a fully functioning and deployable NixOS system.
</p>

<p>
    My main areas of focus are declarative setup, and careful handling of anything that is stateful or
    mutable, with backups, service reloading.
</p>

<p>
    Hopefully, this will encourage you to push yourself and your peers towards really immutable and
    reproducible deployments.
</p>
