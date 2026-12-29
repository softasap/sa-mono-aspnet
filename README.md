sa-mono-aspnet
==============

> ## ⚠️ DISCONTINUED / OBSOLETE — kept for reference only (2026-12-29)
>
> The classic Mono + ASP.NET stack provisioned by this role is considered
> **obsolete/discontinued by the repo owner**. This role is **no longer being
> converted to the current boilerplate and is effectively unmaintained**; it
> is kept for reference only.
>
> Upstream context at abandonment time (verified live 2026-12-29): the role's
> actual payload is the 2015-era **DNX/DNVM** "ASP.NET 5" stack — the DNVM
> bootstrap script (`aspnet/Home/dev/dnvminstall.sh`) returns **404** and
> `github.com/aspnet/Home` redirects to `dotnet/aspnetcore`; DNX was
> discontinued in 2016 in favor of the .NET Core CLI. The `mono/mono` runtime
> has seen **no release since 6.12.0 (Nov 2019)** and no commits since
> 2024-08; the official `download.mono-project.com` package repo tops out at
> **Ubuntu focal / Debian buster** suites (the role itself pins the ancient
> `wheezy` suite), with nothing for any current distro. Distro fallbacks
> cannot serve classic ASP.NET end-to-end on a current matrix: Debian 13
> dropped `mono-xsp4`/`libapache2-mod-mono`, EPEL9 ships a bare mono 6.12
> runtime with no `xsp`/`mod_mono`, and Alpine 3.19 has **no mono packages at
> all**. Classic System.Web ASP.NET does **not** run on modern .NET 6+/8+.
> Consumers needing a maintained stack should migrate to ASP.NET Core on
> .NET 8+ (e.g. via a generic dotnet/aspnet provisioning role).

[![Build Status](https://travis-ci.org/softasap/sa-mono-aspnet.svg?branch=master)](https://travis-ci.org/softasap/sa-mono-aspnet)

Installs recent asp.net stack for linux

Example of use:

<pre>

     - {
         role: "sa-mono-aspnet"
       }


</pre>
