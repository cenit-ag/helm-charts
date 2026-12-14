Release Notes for `cenit-ag/helm-charts/sm`
===

<!-- TOC -->

- [Release Notes for `cenit-ag/helm-charts/sm`](#release-notes-for-cenit-aghelm-chartssm)
- [v3.1.0](#v310)
- [v3.0.0](#v300)
- [v2.2.0](#v220)
- [v2.1.0](#v210)
- [v2.0.7](#v207)
- [v2.0.6](#v206)
- [v2.0.5](#v205)
- [v2.0.4](#v204)
- [v2.0.3](#v203)
- [v2.0.2](#v202)
- [v2.0.1](#v201)
- [v2.0.0](#v200)
- [v1.4.0](#v140)
- [v1.3.2](#v132)
- [v1.3.1](#v131)
- [v1.3.0](#v130)
- [v1.2.0](#v120)
- [v1.1.8](#v118)
- [v1.1.6](#v116)
- [v1.1.5](#v115)
- [v1.1.4](#v114)
- [v1.1.3](#v113)
- [v1.1.2](#v112)

<!-- /TOC -->

# v3.1.0

- New feature: It is now possible and almost ever necessary to add a keystore
  for the server and the agent component that contains the certificate used by
  the webserver.
  By that e.g. subject alternative names can be defined, too.

# v3.0.0

- BREAKING CHANGE!
  Starting with version 5.7.0.0-005 and 5.8.0.0-002 the readiness and lifeness probes
  access a new endpoint (/healthz). Because of technical reasons the ednpoint used
  before can no longer be used by these probes.
  You cannot use the older charts with the newer product versions and you cannot use
  the older charts with the newer product versions!

# v2.2.0

- Typo fixed: `limit` vs/ `limits` in resources.
- Missing security context added to init container in sts.
- Additions and extension in the chart's readme.

# v2.1.0

- Fix for single volume approach: Scaling the agent deployment down and up removed files in the deploy folder. Check your
  properties for single volume. The keyword is always 'singleVolumePersistence'!
- A secret with more than one certificate but only one key will now be handled correctly. All certificates will be
  imported into the trust store.
- Typos in log messages fixed.
- Typos in the chart's README fixed.
- values.yaml examples in the chart's README updated.

# v2.0.7

- Important note about `paxWebSecurity` configuration added to the chart's README. This option is for future use, so do not change the default setting at the moment.

# v2.0.6

- Indentation fixed for securityContext and resources sections.
- Flag for read only filesystem mounts unified to `readOnly` for all mounts. It looks some K8s implementations are not case sensistive, so we have missed that in the past.

# v2.0.5

- File structure for agent sync changed.

# v2.0.4

- Typo in deployment.yaml in caCerts structure fixed.

# v2.0.3

- Typo in file structure for the single volume approach fixed. The typo was introduced with v2.0.2 and would have caused issues when using the single volume approach for the H2 database volume.

# v2.0.2

- The user can now choose between separate volume claims or a single volume claim for the deploy,
agent sync files and database volumes.
- Documentation in chapter 4 updated.
- New subchapters added to chapter 5 describing singel volume apporach and the jetty security
setting introduced with v2.0.1.

# v2.0.1

- It is now possible to explicitly define the allowed and forbidden TLS protcol versions used by
the web server of the application. Uses a new init-container for this task.
- It is now possible to explicitly define the allowed and forbidden cipher suites used by
the web server of the application. Uses the new init-container for this task.
- Settings documentation in chapter 4 of the chart's README updated.
- Example of values.yaml in chapter 8 of the chart's README updated.

# v2.0.0

- BREAKING CHANGES! Read the chart's README carefully. Do not simple update and use this new chart with older
deployments. Most likely it will not work!
- Easier import of root and other certificates.
- Volume mounts rewritten to make things more clear and avoid mounting big volumes below the `karaf` folder.
- extraVolumeMounts no longer supported.
- Slimlined the init-container. An init-container will only be used if there are certifacte imports to be done.
- extraInitContainers no longer supported.

# v1.4.0

- Option to define internal admin password removed. The password can now only be set from inside the deployed product (server component).

# v1.3.2

- Typo in 1.3.1 fixed. That typo is reported as a warning or an error when trying to deploy the product.

# v1.3.1

DO NOT USE THIS FILE!

- values.yaml redacted.
  - More logical sequence of sections file.
  - Hopefully more helpful comments.
- Chart's README also redacted.

# v1.3.0

- DB_CLOSE_DELAY parameter added to H2 JDBC URL.
- Version used in examples updated to 5.7.0.0-000.
- Note: IBM Java included in the product migrated from Java 11 to Java 21.

# v1.2.0

- No functional but only minimal documentation changes.
- H2 updated from 2.1.x to 2.2.x
  - **Important** If you are using H2 read the Release Notes before updating!
- New operating UI based upon Angular
- New features: Maintenance mode and tag manager. Both only accessible in the new UI.
- User management now also available in the new UI.

# v1.1.8

- Use this version for 5.5.11.0-003 and 5.5.11.0-004.
- IBM Java 11 JRE updated
- Apache Karaf updated
- H2 updated.
- Security fixes
  - These fixes also have an effect on the URL to be used in the readiness and liveness probes.

# v1.1.6

- Fix issue with mounting and importing CA certificates
- Add notice regarding mounted log volumes in documentation

# v1.1.5

- Remove default value of `0` for `agent.podSecurityContext.runAsGroup` to avoid issues on many clusters
- Add warning in documentation regarding the defaut `reclaimPolicy` being set to `Delete` by default for most `StorageClasses`
- __BREAKING CHANGE:__ Fix CA certificate import for multiple cases in which multiple certificates are mentioned from the same Kubernetes secret. Check the default `values.yaml` file of the chart for the new configuration format.

# v1.1.4
- Annotations for IBM License Service added.

# v1.1.3
- Set environment variable LOG4J_FORMAT_MSG_NO_LOOKUPS for Server and Agent by default to mitigate CVE-2021-44228. this can be configured using `server.log4jFormatMsgNoLookups` and `agent.log4jFormatMsgNoLookups`, but it is strongly recommended to keep the default value of `true`.
- Disable MV Storage Engine for H2 configuration database by default. __IMPORTANT:__ If you want to keep MV Store, set ... to `true`. Otherwise export the Server's configuration (see "Administration" panel in the UI) and re-import the configuration after the upgrade.
- Add parameter `server.ingress.ingressClassName` with a default value `nginx`.

# v1.1.2
- Add `server.caCerts` list to allow import of certificates into `cacerts` trust store of SM Server JVM
