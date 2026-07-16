# Steps for Customizing Stripes for SUL
After cloning the fork, be sure to set folio-org/platform-lsp as "upstream" repo: `git remote add upstream git@github.com:folio-org/platform-lsp`
1. `git fetch --tags upstream`
1. Checkout a branch for the flower release: `git checkout -b {new branch-name}-{namespace} {upstream version tag}`, e.g. `git checkout -b R1-2025-csp-4-eureka-test R1-2025-csp-4`
1. Copy the docker folder from another branch: `git checkout {current branch-name}-{namespace} -- docker`, e.g. `git checkout R1-2025-csp-7-eureka-dev -- docker`
1. Copy the github actions workflow from another branch: `git checkout {current branch-name}-{namespace} -- .github/workflows/push.yml`
1. Copy the tenant-assets folder from another branch: `git checkout {current branch-name}-{namespace} -- tenant-assets`
1. Check for changes needed to Dockerfile, nginx.conf, and stripes.config.js: `git diff {current branch-name}-{namespace}`
1. Modify stripes.modules.js, removing any modules we do not want to expose in the FOLIO UI
1. Commit the changes and push a new branch to origin.

### Dockerfile modifications
* Update OKAPI_URL, TENANT_ID, REGISTRY (should be folio not folioci) env vars
* Move `RUN yarn build output $BUILD_ARGS` to after COPY of css files:
```
COPY tenant-assets/MainNav.css node_modules/@folio/stripes-core/src/components/MainNav
COPY tenant-assets/Pane.css node_modules/@folio/stripes-components/lib/Pane
RUN yarn build output $BUILD_ARGS
```
* Modify the section:
```
# Configure nginx and entrypoint
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY docker/entrypoint.sh /usr/bin/entrypoint.sh
RUN mkdir /usr/share/nginx/html/sul
COPY tenant-assets/logo.png /usr/share/nginx/html/sul/logo.png
```

### nginx.conf modifications
Add location block:
```
location /sul {
    alias /usr/share/nginx/html/sul/;
  }
```

### stripes.config.js modifications
* Update url, uiUrl, and authnUrl for the environment this stripes image is for
* Update config section:
```
  config: {
    isEureka: true,
    hasAllPerms: false,
    welcomeMessage: 'FOLIO DEV Sunflower CSP 7 - Stanford University',
    platformName: 'FOLIO DEV Sunflower CSP 7',
    helpUrl: 'https://sites.google.com/stanford.edu/folio-training-central/help',
    logCategories: 'core,path,action,xhr',
    useSecureTokens: true,
    idleSessionWarningSeconds: 60,
    logPrefix: '--',
    maxUnpagedResourceCount: 2000,
    showPerms: false,
    aboutInstallDate: '2026-06-08',
    aboutInstallMessage: 'Eureka Dev Sunflower CSP 7',
    enableEcsRequests: false,
    isSingleTenant: true,
    tenantOptions: {sul: {name: "sul", clientId: "sul-application"}}
  }
```
* Update the branding section:
```
branding: {
    logo: {
      src: './tenant-assets/logo.png',
      alt: 'Stanford University',
    },
    favicon: {
      src: './tenant-assets/stanford-favicon.png',
    },
  }
```
### tenant-assets/MainNav.css modifications
We use a different navigation bar background colors for each dev/test/stage environment. Update the `--main-nav-background-color` field to the following:
| env | rgb value |
| --- | --- |
| folio-dev | rgb(21, 96, 189); |
| folio-test | rgb(0, 128, 128); |
| folio-stage | rgb(233, 116, 81); |
| folio-prod | rgb(0,0,0,.8) |