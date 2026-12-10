# uSync.Umbraco.Commerce

[![uSync.Umbraco.Commerce versions](https://releases.jumoo.co.uk/badges/versions/uSync.Umbraco.Commerce.svg)](https://releases.jumoo.co.uk/package.html?name=uSync.Umbraco.Commerce)
[![uSync.Umbraco.Commerce downloads](https://releases.jumoo.co.uk/badges/downloads/uSync.Umbraco.Commerce.svg)](https://www.nuget.org/packages/uSync.Umbraco.Commerce)

uSync serializers and handlers for [Umbraco Commerce](https://umbraco.com/products/add-ons/commerce/),
the eCommerce solution for Umbraco.

Extends [uSync](https://github.com/KevinJump/uSync) so store settings — stores, currencies,
countries, regions, tax classes, shipping/payment methods, order statuses, and email/print/export
templates — export and import as config files, the same way uSync handles content types and the
rest of the backoffice. Discounts and gift cards are supported too, opt-in.

Published as `uSync.Umbraco.Commerce`, targeting `net11.0` / Umbraco 19.

This is the `v19/main` branch, the Umbraco 19 release line. The Umbraco 18 line lives on
[`v18/main`](https://github.com/Jumoo/uSync.Umbraco.Commerce/tree/v18/main).

> Requires both uSync and Umbraco Commerce installed — this is a bridge between the two, not a
> standalone package.

## Settings

| Config key | Default | Effect |
| --- | --- | --- |
| `uSync:Commerce:SyncDiscounts` | `false` | Enables the discount handler |
| `uSync:Commerce:SyncGiftCards` | `false` | Enables the gift card handler |

Both default to off — enabling them changes what a `uSync export` produces, so it's opt-in
rather than a silent behaviour change on upgrade.

## uSync.Complete push and pull

`uSync.Umbraco.Commerce.Complete` adds uSync.Complete's **Push** and **Pull** actions to Umbraco
Commerce store settings, so a store or a single setting can be sent between servers from the
backoffice. Install it alongside uSync.Complete; it brings `uSync.Umbraco.Commerce` with it.

The actions appear on a store in the Settings section (which pushes the store and all of its
settings) and on individual locations, order statuses, countries, regions, currencies, payment
and shipping methods, tax classes, email/print/export templates, discounts and gift cards.
Discounts and gift cards still need the settings above turned on to sync.

## Repository layout

| Path | What it is |
| --- | --- |
| `src/uSync.Umbraco.Commerce` | The main package |
| `src/uSync.Umbraco.Commerce.Complete` | The uSync.Complete push/pull menus, a second package |
| `dist/build-package.ps1` | Local packaging script, for a package you don't want to release |

`uSync.Umbraco.Commerce.slnx` references `test/Commerce.Site`, a local test setup that is **not**
in the repository — `.gitignore` excludes `test/`. Build the package projects directly, which is
what CI does.

## Building

Requires the .NET SDK pinned in [`global.json`](global.json), and Node (LTS) for the Complete
project, whose `Client` folder is built by `npm` as part of `dotnet build`. The Complete project
references the main one, so building it builds both:

```bash
dotnet build src/uSync.Umbraco.Commerce.Complete/uSync.Umbraco.Commerce.Complete.csproj -c Release
```

Shared build and package metadata lives in [`Directory.Build.props`](Directory.Build.props).
Restores are locked, so if you change a dependency you have to commit the regenerated lock file
alongside it:

```bash
dotnet restore src/uSync.Umbraco.Commerce.Complete/uSync.Umbraco.Commerce.Complete.csproj --force-evaluate --source https://api.nuget.org/v3/index.json
```

`--source` is not optional. The lock file records a content hash per package, and nuget.org
repository-signs what it serves — so a hash taken from a locally built `.nupkg` (a folder feed,
or one already in the global packages cache) never validates against nuget.org, and CI fails the
`--locked-mode` restore with NU1403.

## Releasing

Pushing a `v{version}` tag on `v19/main` (or `v18/main`, for the 18.x line) publishes to NuGet:

```bash
git tag v19.0.0 && git push origin v19.0.0
```

The tag is the version — `v19.0.0` publishes `19.0.0`. The workflow refuses to run if the tag
isn't a valid version, or if the tagged commit isn't on a release branch.

**Pushing the tag publishes.** Nothing pauses for approval — environment protection rules aren't
available on private repositories at this plan level — so the deliberate step is creating the tag
itself. Publishing a draft GitHub release is the usual way to do that, and gives you somewhere to
write the release notes first. A published version can be delisted but never replaced.

Authentication is [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing) —
the job exchanges a GitHub OIDC token for a short-lived NuGet key, so there is no API key stored
in the repository.

Every push to `v19/main` also builds a package and uploads it as a build artifact, so a release
candidate can be tested without publishing anything.

## Contributing

Please read [SECURITY.md](SECURITY.md) before reporting anything security related, and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before taking part.

## Licence

[MIT](LICENSE.md).
