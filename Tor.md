> [[Wiki|Home]] ▸ **Tor**

[Tor ("the Onion router")](https://www.torproject.org/) is an anonymizing overlay network known as a [mix network (or "mixnet" for short)](https://en.wikipedia.org/wiki/Mix_network). It sits in between your application(s) and your network connection, providing an extra layer of protection between your (self-hosted) services and the public Internet (or "clearnet"). Tor is useful for [privacy-enhanced communication](https://ricochet.im/), cryptographic naming services (through its [Onion service or “hidden service” features](https://github.com/AnarchoTechNYC/meta/wiki/Onion-services)), and [firewall traversing (NAT punching)](https://en.wikipedia.org/wiki/Hole_punching_(networking)) capabilities.

Tor is often used by red teamers (attackers) to help obscure their true location from discovery by blue teamers (defenders). It is not a foolproof tool, however. This page offers a cursory treatment of valuable resources related to attacking Tor users, whether human (end users) or machine (servers).

1. [De-anonymization attacks](#de-anonymization-attacks)
    1. [De-anonymizing Onion sites](#de-anonymizing-onion-sites)
        1. [`localhost` bypass attack](#localhost-bypass-attack)
        1. [Clearnet correlation attack](#clearnet-correlation-attack)
    1. [De-anonymizing Tor end users](#de-anonymizing-tor-end-users)
1. [Tools](#tools)

# De-anonymization attacks

Since the purpose of Tor is to prevent the discovery of a machine's true IP address (i.e., network anonymity), an important class of attacks against Tor users is de-anonymization. Generally speaking, Tor users are either end users or server operators. End users are humans using Tor via, for example, the [Tor Browser](https://www.torproject.org/projects/torbrowser.html). Server operators (aka "system administrators" or "sysadmins") are humans who manage the machines to which end users connect using the Tor Browser. For the purposes of discussing attacks on Tor, these machines are known as *Onion sites*.

## De-anonymizing Onion sites

### `localhost` bypass attack

> 🚧 TK-TODO
>
> Basically, send a header like `Host: localhost` or `Host: 127.0.0.1` to an HTTP server running behind an Onion site and you sometimes get an HTML page which includes everything you need to know to figure out who is running the service. Oops. :P

### Clearnet correlation attack

SSH services are typically used to provide remote login to GNU/Linux machines for an `.onion` address. If the same SSH service is offered on a public IP address, as well as through an Onion service, this will lead to uncovering the IP address of Tor’s hidden service. The following represents a demonstration of this deanonymization technique:

1. Make an SSH connection to the Onion service (using [`torsocks(1)`](https://linux.die.net/man/1/torsocks) to "torify" the `ssh` connection), and note the server's fingerprint:
    ```sh
    $ torsocks ssh root@msydqstlz2kzerdg.onion
    The authenticity of host 'msydqstlz2kzerdg.onion (127.42.42.1)' can't be established.
    RSA key fingerprint a7:93:84:a6:97:fa:25:65:77:c9:58:bb:fe:8e:e2:2f
    Are you sure you want to continue connecting (yes/no)?
    ```
1. Now make an SSH connection to the clearnet service you suspect of being the same server, and again note the server's fingerprint:
    ```sh
    $ ssh root@ahmia.fi
    The authenticity of host 'ahmia.fi (46.19.38.63)' can't be established.
    RSA key fingerprint a7:93:84:a6:97:fa:25:65:77:c9:58:bb:fe:8e:e2:2f
    Are you sure you want to continue connecting (yes/no)?
    ```

In the above example, the two domain names (`msydqstlz2kzerdg.onion` and `ahmia.fi`) can be reasonably assured to be the same machine because their SSH server is using the same RSA private key. The IP address for the clearnet service (`46.19.38.63`) is almost certainly the true IP address of the Onion service.

## De-anonymizing Tor end users

# Tools

* [OnionScan](https://onionscan.org/) - Tool for investigating the Dark Web by finding operational security issues introduced by Tor hidden service operators.

***

See also: [🌐 Favorite conference talks](https://github.com/AnarchoTechNYC/meta/wiki/Favorite-conference-talks).