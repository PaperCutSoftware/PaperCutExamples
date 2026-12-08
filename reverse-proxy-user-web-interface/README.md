# Example: Restricting internet access to the PaperCut MF User web interface with HAProxy and Anubis

> [!CAUTION]
> **This is an example only. It is not supported by PaperCut and is not intended for production use.**
>
> It demonstrates one possible way to apply the guidance in [Best practices for Application Server security hardening](https://www.papercut.com/kb/Main/AppServerSecurityHardening/). It hasn't been hardened, performance tested or validated for any particular environment.
>
> Docker, HAProxy, and Anubis were used for this example as they are open source and well documented. This is not intended as a recommendation that these tools specifically be used if adapting the example approach. Third-party reverse proxies, web application firewalls, network load balancers, traffic filtering/monitoring tools, etc., should be carefully selected for production use, and should always be those which you are comfortable administrating.
>
> PaperCut Support can't help you install, configure, troubleshoot or maintain Docker, HAProxy, Anubis or any other third-party software used in this example. If you adapt any part of it, you are responsible for reviewing, securing, testing and maintaining it. Have someone with expertise in these tools review your configuration before it handles real traffic.

## Overview

PaperCut MF is designed to run on your internal network, and its web interfaces should never be exposed directly to the public internet. Some organizations still need users to reach the **User web interface** from outside their trusted network, for example to check their balance, view print history or use Web Print.

This example places two components in front of the PaperCut MF Application Server:

1. **[HAProxy](https://www.haproxy.org/)** is the internet-facing reverse proxy. It terminates HTTPS and **denies every request by default**, allowing through only the paths used by the User web interface. Requests for the Admin web interface (`/admin` and admin pages under `/app`) and everything else are rejected.
2. **[Anubis](https://github.com/TecharoHQ/anubis)** sits between HAProxy and PaperCut MF. It challenges suspected bots and automated clients, typically with a short proof-of-work check in the browser, before it passes requests on to the Application Server.

```
Internet ──► HAProxy (80/443) ──► Anubis (internal only) ──► PaperCut MF Application Server
             path allow list        bot challenge             (internal network)
             TLS termination
```

## Files

| File | Purpose |
|---|---|
| `compose.yaml` | Docker Compose file that runs HAProxy and Anubis. |
| `Dockerfile` | Builds the HAProxy image with `haproxy.cfg` included. |
| `haproxy.cfg` | HAProxy configuration: TLS settings, the allow list of User web interface paths, HTTP to HTTPS redirection and the HSTS header. |
| `botPolicy.yaml` | Anubis policy: which clients to allow, challenge or deny, and how hard the challenges are. |
| `env.example` | Example environment file. Copy it to `.env` and set your own values. |

## What the HAProxy configuration allows

HAProxy redirects requests for `/` to `/user` (the User web interface login page) and denies all requests except those that match the following:

| Purpose | Paths | Match type |
|---|---|---|
| User web interface login | `/user`, `/app` | Exact path (`/app` with no query string) |
| Summary | `/app?service=page/UserSummary`, `/app?service=chart/UserSummary` | Exact path and query string |
| Rates | `/app?service=page/UserRates` | Exact path and query string |
| Recent print jobs | `/app?service=page/1/UserPrintLogs` | Exact path and query string |
| Transaction history | `/app?service=page/UserTransactions` | Exact path and query string |
| Redeem TopUp/Pre-Paid Card | `/app?service=page/UserTopUpCards` | Exact path and query string |
| Web Print | `/app?service=page/UserWebPrint`, `/app?service=action/1/UserWebPrint`, `/app?service=action/1/UserWebPrint/0/$ActionLink`, `/upload/`, `/rpc/web-print/` | Exact path and query string; path prefix for `/upload/` and `/rpc/web-print/` |
| Environmental Dashboard | `/environment/`, `/env-dashboard/` | Path prefix |
| Static resources | `/js/`, `/css/`, `/images/` | Path prefix |
| Anubis challenge resources | `/.within.website/x/` | Path prefix |
| ACME certificate validation (optional) | `/.well-known/acme-challenge/` | Path prefix |

The **Change Details** pages are left out on purpose, so users can't change their own card/ID number, PIN or password from outside your network. Remove any rows for features you don't use, such as TopUp/Pre-Paid Cards or Web Print. The pages in the User web interface can change between PaperCut MF releases, so test the rules again after each upgrade.

## Prerequisites

- A host with Docker Engine and Docker Compose that can reach the PaperCut MF Application Server on its web port.
- A PaperCut MF Application Server running the latest version of PaperCut MF.
- For anything beyond a lab test, a DNS name for the proxy and a certificate signed by a trusted certificate authority.

## Try it in a test environment

1. Copy `env.example` to `.env`.
2. In `.env`, set `PAPERCUT_TARGET` to the address of your PaperCut MF Application Server, for example `http://192.0.2.10:9191`.

   > [!IMPORTANT]
   > Use the network IP address or DNS name of the server, even if PaperCut MF runs on the same computer as Docker. Don't use `localhost` or `127.0.0.1`: inside a container, these refer to the container itself, not to the host or the Application Server.

3. In `.env`, set `ANUBIS_IMAGE_TAG` and `HAPROXY_IMAGE_TAG` to the versions of Anubis and HAProxy you want to test with. Pin specific versions rather than using `latest`, so that an update doesn't change behavior without you knowing.
4. Start the containers:

   ```sh
   docker compose up -d --build
   ```

5. In a browser, go to `https://<proxy-address>/`. You should be redirected to the User web interface login page, possibly after a short Anubis check. Your browser will warn about the certificate, because the example generates a self-signed certificate at startup.
6. Check that you can log in and use the User web interface features you have allowed.
7. Check that blocked paths are denied. For example, `https://<proxy-address>/admin` should return HTTP 403.
8. To stop the containers:

   ```sh
   docker compose down
   ```

## Configure PaperCut MF

Configure the following in the PaperCut MF Admin web interface. You must reach it from your internal network, not through this proxy.

- **Trusted Proxy Servers:** In **Options > Advanced > Security**, add the IP address that PaperCut MF sees connections from. With this example, that's the Docker host's address. PaperCut MF then uses the `X-Forwarded-For` header to identify the original client. Check the Application Log to confirm that client IP addresses are recorded correctly.
- **Allowed admin IP addresses:** In the same section, limit admin access to your administrators' devices or management networks. The Docker host should not be in this list, so that admin logins can't come through the proxy even if a proxy rule is misconfigured.
- **User self-service options:** Turn off options that let users change their own card/ID number, PIN or password, unless you need them.

For details, see [Best practices for Application Server security hardening](https://www.papercut.com/kb/Main/AppServerSecurityHardening/) and [Restrict access to the Application Server](https://www.papercut.com/help/manuals/ng-mf/common/sys-security-options-restrict-access/).

## Before you adapt this example

This example takes shortcuts that are fine in a lab but not in a real deployment. At a minimum, address the following:

- [ ] **Certificate:** Replace the self-signed certificate with one signed by a trusted certificate authority. `haproxy.cfg` includes commented-out settings for automatic certificates via ACME (Let's Encrypt).
- [ ] **Encryption to the Application Server:** The example connects from Anubis to PaperCut MF over plain HTTP on port 9191. Use HTTPS on port 9192 with certificate verification instead. In this example, that connection is made by Anubis (set by `PAPERCUT_TARGET`), not by HAProxy. The commented-out `server papercut ...` lines in `haproxy.cfg` would bypass Anubis.
- [ ] **Container versions:** Pin HAProxy and Anubis to tested versions, and keep them up to date with security fixes.
- [ ] **Network exposure:** Make sure only HAProxy is reachable from the internet. Anubis must not publish a port to the host, because it forwards every request it receives to PaperCut MF without HAProxy's path rules. Restrict the Application Server's firewall so that it accepts web traffic from the Docker host and your internal networks only.
- [ ] **Bot policy:** Review `botPolicy.yaml`. The rules that use GeoIP or ASN data need a [Thoth](https://anubis.techaro.lol/docs/admin/thoth) subscription; remove them if you don't have one. Tune the challenge thresholds for your users. Users need a browser with JavaScript enabled to pass some challenges.
- [ ] **Logging and monitoring:** HAProxy and Anubis log to the container output. Forward these logs, together with the PaperCut MF Application Log and Audit Log, to your SIEM or log platform, and alert on unusual activity.
- [ ] **Rate limiting:** Consider adding rate limiting in HAProxy to slow down repeated login attempts.
- [ ] **Availability:** This example runs a single instance of each component, with Anubis storing its state in memory. Plan for redundancy if users depend on this access.

## Support and contributions

This example is provided as is, without warranty or support of any kind, under the terms of this repository's license. PaperCut Support can't help with Docker, HAProxy, Anubis or any configuration derived from this example. For help with those tools, see their documentation and communities:

- [HAProxy documentation](https://docs.haproxy.org/)
- [Anubis documentation](https://anubis.techaro.lol/docs/)
- [Docker documentation](https://docs.docker.com/)

For help with PaperCut MF itself, contact your PaperCut partner or PaperCut Support.

If you find a problem with the example, or a User web interface path that's missing from the allow list, please open an issue in this repository.
