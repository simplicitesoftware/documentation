---
sidebar_position: 200
title: Security guidelines
---

Security guidelines
===================

This document provides guidelines for improving security of applications based on the Simplicité platform.

:::warning[Warning]

These are generic recommendations should be evaluated and adapted based on the specific requirements and context of each implementation.

:::

Platform upgrades
-----------------

The platform regularly receives upgrades that potentially include security-related fixes.
The details of the fixes/changes are available in the release notes.

To ensure security, it is thus **mandatory** to keep deployed instances up-to-date.

Platform variants
-----------------

Up to version 6 the platform is, by default, packaged as 2 variants: "full" and "light" (an other more specific variants may be built on-demand).

The difference between these variants is the number of included 3rd party libs, see the [platform technical documentation website](https://platform.simplicite.io/)
to check which variant matches your requirement.

Docker images variants reflects the above variants and are also declined in JDK, JRE and JVM-less images in order to allow you to choose which Java VM
matches your requirement.

As of version 7 the platform is, by default, packaged as 2 variants: "standard" (equivalent scope of the "light" variant of previous versions)
without development-oriented features and "devel" including development- oriented features.

Securing application endpoints
------------------------------

### Introduction

The Simplicité platform is secure by design: no feature is available without being explicitly granted.

Depending on versions some endpoints giving access to these features are enabled or disabled by default.
A particular attention must be paid to the enabled endpoints.

There are several endpoints available on the Simplicité platform:

- the UI endpoint (`/ui`), always enabled
- the API endpoint (`/api`), enabled by default
- the I/O endpoint (`/io`), enabled by default up to version 6, disabled by default as of version 7
- the Git endpoint (`/git`), enabled by default
- the health endpoint (`/health`), enabled by default up to version 6, disabled by default as of version 7
- the ping endpoint (`/ping`), always enabled
- the Maven repository endpoint (`/maven`), , enabled by default up to version 6, disabled by default as of version 7

Some of them are secured by various authentication mechanisms (internal authentication using username and password or OAuth2/OpenIDConnect or SAML flows
for the UI and API endpoint, username and password for the I/O and Git endpoints), some others are publicly accessible (health, ping and Maven endpoints).

The UI and API endpoints can expose features that have been explicitly granted to be exposed publicly (none by default).

Locally stored passwords must be encrypted/hashed (see the `HASH_PASSWORD` system parameter) and possibly salted according
to the local authentication configuration.

A second authentication factor **should** be enabled: standard TOTP via email, SMS or authentication applications.

:::note[Note]

When possible, using an external authentication mechanism is always a better and more secure approach than using locally
stored password even with a second authentication factor.

:::

In particular, the `designer` user's password **must** be hard to guess (this is also applicable to any user granted with advanced rights)
and changed regularly. A good approach is to use a long password (>32 characters).

Enforcing a second authentication factor (2FA) **should** also be considered. Ideally using an authentication application (e.g. Google or Microsoft Authenticator).

Alternatively, the `designer` user can be deactivated (or only some of its rights), at least when not used.
Not being able to use the `designer` user requires using importspec mechanism for automated business module imports at startup.

### UI endpoint

The UI endpoint has some public (non authenticated) components that may be used for the purpose of explicitly exposing some features publicly.

Particular attention **must** be paid to what is granted to the `public` user (through its default `PUBLIC` group or any other group that is granted)

### API endpoint

If the API endpoint is not used, it **should** be disabled by setting the private system parameter `USE_API` to `no`.

If it is only used from a limited set of origins, access to this endpoint **should** be filtered (e.g. by using the "whitelist" Docker
configuration or, better, by a reverse proxy-level filtering).

If the API endpoint is only used for public APIs or using API tokens obtained otherwise (e.g. in the UI or from an external authentication provider),
the API login **should** be disabled by setting the private system parameter `API_LOGIN_MODE` to `no`.
ANd if the API endpoint is supposed to be used only by users having the status "webservices only" the `API_LOGIN_MODE` should be set to `restricted`.

At minimum, the API tester page **should** be disabled by setting the private system parameter `USE_API_TESTER` to `no`
(which is the case by default as of version 7).

For more information on default API authentication mechanisms, see [this document](/docs/integration/webservices/services-auth).

### I/O endpoint

Access to the I/O endpoint **must** be secured. As of major version 7 it is disabled by default.

The I/O endpoint is dedicated for batch integration (data import/exports) and thus should only be accessed
from legitimate origins for these types of processes.

When the I/O endpoint is not used, it **may** be disabled by setting the private system parameter `USE_IO` to `no`.

If it is only used from a limited set of origins, access to this endpoint **should** be filtered (e.g. by using the "whitelist" Docker configuration
or, better, by a reverse proxy-level filtering).

As of version 7, this endpoint is disabled by default.

At minimum, the I/O tester page **should** be disabled by setting the private system parameter `USE_IO_TESTER` to `no`.
(which is the case by default as of version 7).

For more information default on I/O authentication mechanisms, see [this document](/docs/integration/webservices/io-commandline).

:::note[Note]

As of version 5 the `io.password` JVM argument or the `IO_PASSWORD` environment variable can also be used to authenticate calls to this endpoint
which can contain either a plain text password (not recommended) or a non-salted hashed password using the configured hashing algorithm.

Don't use it unless there is a good reason (e.g. if the deployment is a multiple-nodes deployment sharing the environment variable as I/O credentials).

:::

:::warning[Important]

Before version 7, the I/O endpoint was needed by multiple-nodes deployments to allow propagating various application-wide events amongst nodes
(e.g. clear cache). If not used for another purpose the endpoint **must** be secured to only allow traffic between nodes.

As of version 7, the nodes use a dedicated node services endpoint `/peer` instead
(see [node services](#node-services-for-multiple-nodes-deployments)):
the I/O endpoint and its credentials are no more required between the nodes, and an I/O call from a node is logged as deprecated
(e.g. a node not yet upgraded during a rolling upgrade).

:::

### Node services for multiple-nodes deployments

As of version 7.0, the nodes of a cluster propagate the application-wide events amongst nodes (server-side events,
clear cache, cron restart, sessions count) thru the dedicated technical endpoint `/peer`, without the I/O endpoint
(which should be closed for external security reasons).

This endpoint is outside the UI endpoint and is not a public component: it is reserved to the nodes, without user session,
and only accepts the requests signed by a registered node of the cluster with a secret shared by the nodes, never sent over the network.
No business object, external object or module component can be exposed on this endpoint.

The cluster secret **should** be passed to all the nodes as the `cluster.secret` JVM argument
or the `CLUSTER_SECRET` environment variable (at least 32 characters, same value on all the nodes).
Otherwise, a random secret is generated in the `CLUSTER_SECRET` system parameter by the first node:
this runtime parameter is private (never sent to the UI or APIs) but stored in the database and readable by the users
granted to the system parameters, so its value **should** rather be an environment variable substitution tag `[ENV:...]` (see [secrets](#secrets)).

The nodes call each other on their internal URLs (cluster endpoints), not thru the load balancer:
the `/peer` path **must** be open between the nodes (on their cluster endpoints) and **must** be blocked
on the public reverse proxy or load balancer, and the traffic between the nodes **should** ideally use HTTPS in production.

### Git endpoint

If the Git endpoint is used, its access **must** be secured.

This Git endpoint is only supposed to be used for business modules Git push/pull and thus should only be accessed
from legitimate origins for these types of usage.

In production business modules installation/upgrades **should** rather use other import modes
than Git pushes on this endpoint (importspec in particular).

If the Git endpoint is not used, it **must** be disabled by setting the private system parameter `USE_GIT` to `no`.

If it is only used from a limited set of origins, access to this endpoint **should** be filtered
(e.g. by using the "whitelist" Docker configuration or, better, by a reverse proxy-level filtering)

:::note[Note]

Disabling the Git endpoint does not prevent importing business modules from external Git repositories
either from the UI or from the importspec mechanism.

:::

### Maven repository

The instance exposes a Maven repository of the 3rd party Java components on the `/maven` URI.
This is only relevant in development.

In production, this Maven repository **should** be disabled by setting the `USE_MAVEN` system parameter to `no`.
as this development-oriented feature is useless.

If it is only used from a limited set of origins, access to this endpoint **should** be filtered
(e.g. by using the "whitelist" Docker configuration or, better, by a reverse proxy-level filtering)

As of version 7, this endpoint is forced disabled unless the platform is explicitly started in development mode.

:::node[Note]

This 3rd party components list is anyway public on the [platform technical documentation website](https://platform.simplicite.io/).

:::

### Health-check

The `/health` page/service allows obtaining health-check technical information on a running instance.
As of major version 7 the scope of the data returned by the default health check is reduced by default.

Access to this URI **should** be secured by restricting access to the only IP in charge of technical monitoring.

This page/service can also be disabled by setting the `USE_HEALTH` system parameter to `no`.
This is relevant to disable it completely if, for instance, the JMX services of the platform (or a third party monitoring toolset)
are used for platform monitoring.

If it is only used from a limited set of origins, access to this endpoint **should** be filtered (e.g. by using the "whitelist" Docker
configuration or, better, by a reverse proxy-level filtering).

As of version 6, a platform hook allows you to customize the health check in order to adapt it to your requirement.

As of version 7, this page/service is disabled by default.

:::warning[Important]

Despite of it historical name, the `/health` page/service **must** never be used for simple health check supervision,
the appropriate URi tu use for efficient health check is `/ping` which does not give any information on the instance
except that it is up and running.

:::

### Raw data services

The instance exposes raw data services typically to retrieve raw-formatted from external Office tools
(e.g. old Microsoft Excel versions).

Although it does not grant additional access compared to other types of API/UI services,
if it not used it **should** be disabled by setting the `USE_RAW_SERVICES` system parameter to `no`.
As of major version 7 it is disabled by default.

### Legacy SOAP data services

The instance exposes the **legacy** SOAP services.

Although it does not grant additional access compared to other types of API/UI services,
if it not used it **should** be disabled by setting the `USE_SOAP_SERVICES` system parameter to `no`.
As of major version 7 it is disabled by default.

:::warning

These SOAP services are deprecated as of major version 7.

:::

### Recycle bin directory

The documents attached to business data are not physically deleted but copied to the recycle bin directory (in order to be able to restore them if needed).
This recycle bin is also used to quarantine orphan documents.

If no potential restoration is needed its location **should** be changed using the `RECYCLEBIN_DIR` system parameter
to a "null" directory (e.g. `/dev/null`) or, as of version 6, disabled by using the `none` value.

Securing your application's configuration and custom code
---------------------------------------------------------

### Public rights

Care must be taken regarding what is granted to the `public` user (typically through the `PUBLIC` group or by additional responsibilities
associated to this user) because everything granted to this user is made available on the public UI components

### Private system parameters

Ensure that all system parameters that hold confidential data that should not be available elsewhere than on the server side
(e.g. services credentials, passwords, ...) are configured as _Private_ type.

### Secrets

All secrets **should** be passed to the platform as environment variables in order to prevent them to be accessible and potentially altered
at runtime.

As of version 6, all system parameters can be fully overridden by a corresponding environment variable
named `SIMPLICITE_SYSPARAM_<name of the system parameter>`.

It is also possible to configure some configuration items (e.g. system parameters, modules settings, ...)
using environment variable substitution tags `[ENV:...]`.

It is highly recommended to use these mechanisms for all secret/sensible pieces of data and credentials such as:
usernames, passwords, secrets, encryption keys, URLs, ...
(e.g. the cluster secret of a multiple-nodes deployment, see [node services](#node-services-for-multiple-nodes-deployments)).

### Business object filtering

If there is a business object with dynamic filtering rules (e.g. implemented in the `postLoad` hook based on rules
on user's responsibilities and/or business object instance name), `1=2` **should** be set as the default static filtering rule.

As a matter of fact, if for any reason the code is not working well it will result in giving no access to any data instead of
giving access to all data.

### Forbidden fields

An _invisible_ business object field is still visible if the HTML of the UI is inspected and is still available on the API calls.
To ensure a field is only usable on the server side, it **must** be marked as _Forbidden_.

As above for filtering, if a field's visibility is dynamically set by code, ensure it is configured as _Forbidden_ in the static configuration.
If for any reason the code does not work, the field will remain by default not available.

### Cross site scripting vulnerabilities

If a **custom** page is implemented (e.g. via an external object), ensure to take into account the risk of
cross site scripting vulnerabilities (passing `<script>` or `<svg>` with script in a HTTP parameter).

Basic protection is to systematically display values obtained from HTTP parameters using `Tool.toHTML/toJS`.

The platform code implements such XSS prevention on all pages.

### SQL injection vulnerabilities

If **custom** SQL statements are written, ensure to take into account the risk of SQL injection vulnerabilities.

Basic protection is to systematically use host variables or, at least, protect the values inserted in SQL statements using `Tool.toSQL`.

The platform code implements such SQL injection prevention for all SQL statements.

### Restrict uploadable document or images MIME type

If objects include document or image type fields, a list of allowed MIME types **should** be explicitly added at the associated "book shells" record level.

### Restrict uploadable size for document or images

The maximum upload size of documents or images can be restricted by using the `MAX_UPLOAD_SIZE` system parameter.

Note that it is recommended to set such an upload size limit at Tomcat level and/or at the reverse proxy level.

### CRCF protection

If a **custom** page with a form is implemented, ensure to implement a CRCF protection mechanism.

The platform code implements such CRCF protection in all page with forms.

### IDOR sensibility

The platform uses technical row ID for all the business and configuration objects. These row IDs are database sequences, thus incremental integers.
Although these row IDs are visible in the HTTP requests, they **are not vulnerable** to [IDOR attacks](https://en.wikipedia.org/wiki/Insecure_direct_object_reference).

As a matter for fact Simplicité **always** checks that the requesting user has access to the requested business object's record
denoted by the passed row ID (which is the prime prevention described by the [OSWASP](https://owasp.org/www-community/attacks/insecure_direct_object_reference#how-to-prevent)).

In other words, forging custom HTTP request by guessing possible row IDs does not give any not allowed access.

Note that the resources' configuration object is, by construction, public (it is primarily dedicated to HTML, JS, CSS, ... files),
therefore you **must** avoid to put any sensible business file in a resource record as they can be discovered by row ID guessing.

And, if you need to expose some business objects publicly thru HTTP requests using the row ID, make sure to implement a dedicated alternate
access enforcement mechanism (e.g. one time codes).

### Low level tools

System users (such as `designer`) have access by default to low level tools on the generic UI (database and document database browsers).
These tools are standard external objects that **should** be inhibited by removing grants on them if they are not used.

### Data encryption

Built-in (see the Data Encryption part in [code examples](/docs/core/codexamples/advanced-code-examples)) or third party data encryption should be used,
especially when the database access is not limited to the application.

### Internal authentication

If internal authentication is used, securing it **should** be considered by adding a second authentication factor (2FA) and/or by implementing
custom rules (e.g.: disabling a login after a certain amount of erroneous password entry or enforcing appropriate password validation rules).
See [this document](/docs/authentication/internal-auth) for details.

The appropriate internal password hashing algorithm **should** also be used by setting the `HASH_PASSWORD` system parameter
(note that changing this algorithm will require that all users change their password).

The "salting" of the above hashed internal password **should** also be enabled using the flag system parameter `SALT_PASSWORD=yes`
(note that changing this flag will require that all users
change their password). As of version 6.2, a "pepper" string can also be added to this "salting" by configuring
an environment variable `HASH_PASSWORD_PEPPER` or a JVM property `hash.password.pepper`
(note that adding or changing this pepper string will also require that all users change their password).

Consider implementing an anti-brute policy by using appropriate `PlatformHooks`.
See [this document](/docs/authentication/internal-auth#anti-brute-force-attacks) for a comprehensive example.

Ensure the "god mode" (the ability to log in as any user) is disabled or restricted to the relevant users (e.g. support team).
The principle is to set the private system parameter `GOD_MODE_USER` to `no` and override it by user only for the relevant users.

If all or some users don't always use a strictly personal browser, the ability of the browser to keep track
of the non-expired user tokens **should** also be disabled
(this allows switching between these users). This can be done by setting the private system parameter `USE_CHANGE_USER` to `no`.

### Custom HTTP headers

Although it should rather be done at the reverse proxy level (or at Tomcat level), it is possible to add custom HTTP headers
to all responses by setting the `HTTP_HEADERS` system parameter.

The following example, that should be adapted to specific needs, does the following:

- The CSP policy is, by default, tailored to Simplicité's **internal** needs but it can be customized for the application's actual needs by:
  - Adding `https://platform.simplicite.io` in the `connect-src` section for up-to-date platform version check
  - Adding `https://tile.openstreetmap.org` in the `img-src` section if using OpenStreetMaps maps
  - Adding `https://view.officeapps.live.com` in the `frame-src` section if using the Office documents previews
  - Adding `https://fonts.googleapis.com` in the `style-src` section and `https://fonts.gstatic.com`
    in the `font-src` section if using Google Fonts&reg; fonts
  - etc.
- A report-only CSP policy with a scripts nonce lists in the browser console what a stricter policy would block, without blocking anything
  (see [scripts nonce](#scripts-nonce) below)
- STS should be set, 1 year is generally considered a good value
- iframes limited to those of same origin (only needed if some custom components uses iframes, Simplicité itself does not use them)
- deactivated XSS protection because a proper CORS policy is a better approach and thus **must be implemented**
- specified referrer policy
- specified permissions policy

```json
{
    "Content-Security-Policy": "default-src 'self'; img-src 'self' data: blob:; script-src 'self' 'unsafe-inline' 'unsafe-eval' blob:; style-src 'self' 'unsafe-inline'; font-src 'self' data:; connect-src 'self'",
    "Content-Security-Policy-Report-Only": "script-src 'nonce-[NONCE]' 'strict-dynamic' 'unsafe-eval' 'unsafe-inline' 'self' blob:; worker-src 'self' blob:; object-src 'none'; base-uri 'self'",
    "Strict-Transport-Security": "max-age=31536000",
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "SAMEORIGIN",
    "X-XSS-Protection": "0",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    "Permissions-Policy": "unload=(self)"
}
```

#### Scripts nonce

Since version 7.0, the `'unsafe-inline'` of the `script-src` directive can be replaced by a **nonce**:
a random value generated for each response, that the browser requires on the scripts of the page.

The `[NONCE]` placeholder can be used in the value of a header of `HTTP_HEADERS`: it is replaced by the nonce of each response,
and the platform adds the same nonce to the scripts it generates (UI pages, logon page, external objects,
scripts generated by the `HTMLTool` helpers). The scripts of the external objects displayed in the UI are also accepted.

Like the example above, the default value of `HTTP_HEADERS` includes a nonce policy as a **report-only** policy
(`Content-Security-Policy-Report-Only`), next to the enforced one: the browser console lists what the nonce policy would block,
without blocking anything. A customized value **should** keep it, to test the nonce policy before enforcing it:

```json
"Content-Security-Policy-Report-Only": "script-src 'nonce-[NONCE]' 'strict-dynamic' 'unsafe-eval' 'unsafe-inline' 'self' blob:; worker-src 'self' blob:; object-src 'none'; base-uri 'self'"
```

- `'strict-dynamic'` trusts the scripts loaded by the trusted scripts (the UI loads its components dynamically)
- `'unsafe-inline' 'self' blob:` are ignored by the browsers that support the nonces and `'strict-dynamic'`: they are only a fallback for older browsers
- `worker-src` is needed for the same reason: the `blob:` of `script-src` is ignored, so the workers created from a `blob:` URL would be blocked
- `'unsafe-eval'` remains needed: the `javascript:` statements of the configuration (menus, shortcuts, actions, views...) are executed by the UI

When the console no longer reports violations on the pages of the application, the `script-src` and `worker-src` directives
of the report-only policy can replace the `script-src` of the enforced `Content-Security-Policy`.

:::warning[Important]

With a nonce, the browsers ignore `'unsafe-inline'`, so the following are blocked:

- the inline event handlers (`onclick="..."`, `onchange="..."`, `onsubmit="..."`...) of the specific code, including the ones generated
  by the deprecated `HTMLTool` methods taking a JavaScript statement (`openForm`, `submit` with an URL,
  `imageJS`, `textInput` and `textareaInput` with `onChange`)
- the links with a `javascript:` URL (`href="javascript:..."`)
- the script tags written by hand, without the `HTMLTool` helpers

:::

The specific code **should** therefore:

- generate its scripts with `HTMLTool.jsBlock`, `jsModuleBlock`, `jsImportMapBlock`, `jsInclude(s)`
  or the resources and extra scripts of the external objects (`addExtraJS`), which add the nonce
  (`ScriptNonce.attribute()` gives the `nonce` attribute of a script tag written otherwise)
- bind the events in a script (e.g. the static `class.js` of an external object) using classes or data attributes,
  instead of inline event handlers

:::note[Note]

A nonce policy can't be set at the reverse proxy level (the nonce changes for each response): it **must** be set in `HTTP_HEADERS`.

:::

### Same-site cookies policy

By default Tomcat sets the same-site cookie to `unset` (see [this page](https://tomcat.apache.org/tomcat-9.0-doc/config/cookie-processor.html)).

This can be changed by uncommenting the `CookieProcessor` block in the `META-INF/context.xml` of the webapp and setting the appropriate value.

:::note[Notes]

- The default value of this Tomcat setting is `lax` if you use our Docker images (or at least or pre-configured Tomcat)
- If an external authentication system such as an OAuth2/OpenIDConnect or SAML IdP is used, `lax` **must** be used instead of `strict`

:::

### Object usage

A feature allows users to get information about other users using the same records.

To avoid this usage data being available, it **should** be disabled by setting the private system parameter `USE_OBJECT_USAGE` to `no`.

#### Development mode (`DEV_MODE`, devmode) {#development-mode}

Some development-oriented features are disabled when the development mode is not enabled.
The development mode can be disabled/enabled (disabled by default) by either the `platform.devmode` JVM property
or by the `DEV_MODE` environment variable.

In production it is highly recommended to have the development mode disabled.

The scope of the features depends on the major version of the platform, see the release notes for details.

Even if development mode is enabled some features may not be relevant anyway, in particular:

- Database access: the grants on the `DBAccess/DBDocAccess` external objects' function can be deactivated or deleted
- Logs viewer page: the grants on the `LogAccess` external object's function can be deactivated or deleted
- Logs forwarded to the browser's console, this can be inhibited by setting the `USE_WEBSOCKETS_LOGS` to `no` for all users
  (by default this system parameter is only enabled for the `designer` user)
- SQL-level adapter: `SQLScript` which is restricted to operation profile but can be safely deleted
- Etc.

These external objects can also simply be deleted, but this should not be done if the possibility to use these tools
for punctual maintenance/investigation activities needs to be kept.

#### Support mode

In some cases the users support teams or _super administrators_ needs to be able to connect as another user.

A feature called _God mode_ allows this. It is disabled by default and can be globally enabled/disabled
using the `platform.godmode=<true|false>` JVM property.

When enabled the access to this feature is managed by the `GOD_MODE` system parameter that is set to `no` but can be overridden on
a per-user basis (e.g. by default the `designer`  user has `GOD_MODE` set to `yes`)

#### Compiler

You can enable/disable the Java compiler by setting the `platform.compiler=<true|false>` JVM property.

:::warning[Warning]

By disabling the compiler you prevent the platform from being able to compile your module's Java sources.

It means that you **must** then package your module with a JAR containing the compiled classes of your sources, or provide this
JAR to the platform otherwise (e.g. by copying it into the `WEB-INF/lib` dir or the webapp).

:::

:::tip

If you don't want to depend **only** on a JVM property for disabling the compilation capabilities of the platform
you can **also** remove the compiler JAR (`WEB-INF/lib/ecj-<x.y.z>.jar`) from the webapp and its equivalent
at Tomcat level (used by Tomcat to compile JSP pages, which is useless for Simplicité).

Don't do it if the compilation is not disabled as described above.

:::

### Document preview

If it is not used or if it is considered as a potential security/confidentiality concern, the document preview feature of the UI
should be disabled by setting the `USE_DOC_PREVIEW` system parameter to `no`.

#### Websockets

The `/ui/<events|lsp|...>` endpoints provides websocket services to provide client-side access to some server-side services: logs, LSP, etc.

It is not a pure matter of security as these are parts of the secured UI endpoint but it can be enabled/disabled
by setting the `platform.websocket=<true|false>` JVM property.

#### Server side events

As of version 6, the `/ui/sse` endpoint provides a service to push messages from server-side to the client to update UI data (counters, locks...).

- The standard SSE protocol uses HTTP GET **asynchronous** so the infrastructure must support this without breaking the socket
- Otherwise, the parameter `USE_SSE` must be set to `no` to disabled this SSE feature: the UI will use polling to refresh some UI data

#### Logging

Sensitive system log events are, by default, set to "Debug" level, this is due to the potentially highly confidential data they exposes in the logs.
It is, in particular, the case of all log events starting with `D` (e.g. `DAUTHSC001`).

The level of these log event should **never** be changed to higher level such as "Information" in production,
this might only be done, when needed and **very temporarily** for **very occasional** tests/checks.

The same logic applies to the `LOG_SQL_SYSTEM` and `LOG_SQL_USER` system parameters which traces all SQL requests in the logs
(note that apart from obvious security reasons, these SQL-level traces are highly resources consuming and thus also have a very negative impact on performances).

#### Custom code linting and static analysis

It is highly recommended to apply static code analysis checks on the module's custom code using a dedicated solution like SonarQube.

It can be pre-configured in the module's settings, e.g.

```json
{
  "maven": {
      "repositoryUrl": "public",
      (...)
  },
  "sonar": {
      "host.url": "<my Sonar server, e.g. https://sonarcloud.io>",
      (...)
  },
  (...)
}
```

And executed on a Git clone (or ZIP/tar.gz export) of the module (Maven must be installed):

```bash
mvn sonar:sonar
```

Note: Sonar credentials must be set as environment variables, e.g. as `SONAR_TOKEN` for SonarCloud

Securing your infrastructure
----------------------------

### Introduction

The Simplicité platform runs on a server infrastructure. It **must** be secured properly by:

- configuring firewalls according to the configuration (the rules may be different whether Simplicité is deployed behind a reverse proxy server or directly)
- restricting access to the command line (VPN, SSH keys, ...) and system accounts
- protecting database credentials
Etc.

Simplicité has no particular requirement at this level, all usual good practices in securing server infrastructure apply.

### Use SSL

Application endpoints **should** always be exposed as HTTPS (SSL). This can be achieved directly at the level of the Tomcat server
that runs Simplicité or at the reverse proxy level (if one has been configured).

### SSH Access

Server infrastructure command line access **should** always use SSH (ideally key-based) authentication (and the keys should be secured by a robust passphrase).

### System updates

- Server infrastructure **must** be kept up-to-date by applying **all** OS-level system updates on the fly.
- The JVM, the Tomcat server, the database server and the corresponding JDBC driver **must** be kept up-to-date.
- Simplicité updates **must** be applied as soon as they are made available

:::danger[Attention]

Our vendor's warranty is **void** on a non up-to-date platform,
keeping the Simplicité platform up-to-date is not just **recommended** it is **mandatory**.

:::

Securing Docker-based deployments
---------------------------------

If the platform is deployed using Docker images, the security of the deployed container(s) can be strengthened by applying an
[**hardened** deployment configuration](https://github.com/simplicitesoftware/docker/blob/master/examples/docker-compose/docker-compose-secure.yml)

In this example, all useless capabilities of the container are disabled, it runs in read only mode and
all working directories are mounted as temporary filesystems volumes.

This example needs to be adjusted to the particular case (e.g. by using persistent volumes instead of temporary volumes where needed, etc.)

Standard Docker images are rebuilt regularly with an up-to-date system base OS, an up-to-date JVM, an up-to-date
Tomcat server and the latest platform revision.

All Tomcat files and directories including the webapp are read only, except the work directories that are writeable to the user running Tomcat.

Deployed containers **must** be updated using the latest Docker images on a regular basis.

And of course, system upgrades **must** also be applied on the host machine on a similar regular basis.

Securing the Simplicité Instance Manager (SIM)
----------------------------------------------

These are specific guidelines for the Simplicité Instances Manager (SIM). See [this document](https:/docs/misc/manager) for details on the SIM.

### SIM credentials

Strong passwords must be used for SIM users passwords (for UI and API access).
Better, SSL client certificates should be used for authentication instead of username/password.

When connecting over SSH, only secured SSH keys should be used.

### SIM access

If you don't use them, disable the UI and the APIs access of the SIM
(the UI relies on the APIs so disabling APIs and not the UI does not make sense).

If you have disabled the UI and the API access you are still able to manage your instances using the CLI from a terminal over SSH
(some advanced features of the SIM are not available thru the UI or the APIs anyway).
