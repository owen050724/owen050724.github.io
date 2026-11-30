---
layout: default
title: Vulnerability Research
description: Responsible disclosure outcomes, public advisories, and research coverage by Yeonoh Park.
permalink: /vulnerabilities/
---

<article class="vulnerability-page" aria-labelledby="vulnerability-page-title">
  <header class="vulnerability-page-header">
    <p class="page-eyebrow">Responsible Disclosure</p>
    <h1 id="vulnerability-page-title">Vulnerability Research</h1>
    <p class="page-introduction">
      Selected public and disclosure-safe outcomes from vulnerability research across open-source
      projects and coordinated disclosure programs. Unpublished technical details remain withheld
      while remediation and advisory work is in progress.
    </p>
  </header>

  <section class="vulnerability-summary" aria-labelledby="vulnerability-summary-title">
    <h2 id="vulnerability-summary-title">Research Summary</h2>
    <dl class="vulnerability-summary-list">
      <div class="summary-metric">
        <dt>Vendor-confirmed outcomes</dt>
        <dd>19</dd>
      </div>
      <div class="summary-metric">
        <dt>Findings with CVE IDs</dt>
        <dd>12</dd>
      </div>
      <div class="summary-metric">
        <dt>Products / workspaces</dt>
        <dd>40</dd>
      </div>
    </dl>
    <p class="summary-period">Report activity recorded from March 22 through September 2, 2026; the three ToolJet records below were checked on November 30. The 19 outcomes comprise fourteen identified cases and five additional vendor-confirmed cases under coordinated disclosure. The three ToolJet findings disclosed on November 9 are separate from the previously counted cases; their November 26 (UTC) CVE publication brings the number of findings with CVE IDs to 12. Each finding is counted once, regardless of CVE assignment or timeline milestones.</p>
  </section>

  <section class="selected-vulnerabilities" aria-labelledby="selected-vulnerabilities-title">
    <header class="section-introduction">
      <h2 id="selected-vulnerabilities-title">Selected Vulnerability Research</h2>
      <p>Published findings describe publicly disclosed causes and impact. Cases still under coordinated disclosure show only disclosure-safe status information.</p>
    </header>

    <div class="vulnerability-record-list">
      <article class="vulnerability-record" id="cve-2026-59210">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-59210 · Dify</p>
          <h3>Vendor-confirmed authorization boundary vulnerability</h3>
        </header>
        <p>
          Reported May 26, 2026. Accepted with a vendor-confirmed code fix. On September 2,
          release-lineage review and focused regression testing confirmed that the fix shipped in
          1.16.0 and remains in 1.17.0; advisory and CVE publication remain pending.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Accepted</dd></div>
          <div><dt>Remediation</dt><dd>Shipped since 1.16.0</dd></div>
          <div><dt>CVE</dt><dd>Reserved</dd></div>
          <div><dt>Disclosure</dt><dd>Advisory pending</dd></div>
          <div><dt>Severity</dt><dd>Medium / 6.3</dd></div>
        </dl>
      </article>

      <article class="vulnerability-record" id="cve-2026-57590">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-57590 · Apache DolphinScheduler</p>
          <h3>Missing project authorization in Task Group APIs</h3>
        </header>
        <p>
          DolphinScheduler's Task Group APIs did not properly verify whether an authenticated user
          could access the project associated with a target Task Group. This could allow unauthorized
          operations across project boundaries.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Confirmed</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-reported fixed in 3.4.3</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Apache: Low (no numeric score) · CISA-ADP: High 8.1 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-57590">
          <a href="{{ '/vulnerabilities/cve-2026-57590/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-57590" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-57590" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://www.openwall.com/lists/oss-security/2026/09/24/3" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="cve-2026-71897">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-71897 · Apache DolphinScheduler</p>
          <h3>Cross-project authorization bypass in workflow batch copy and move</h3>
        </header>
        <p>
          DolphinScheduler's batch copy and move operations did not correctly enforce project
          authorization for the workflows being operated on. An authenticated user could copy or
          move workflows from projects they were not permitted to access.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Confirmed</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-reported fixed in 3.4.3</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Apache: Moderate (no numeric score) · CISA-ADP: Medium 4.3 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-71897">
          <a href="{{ '/vulnerabilities/cve-2026-71897/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-71897" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-71897" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://www.openwall.com/lists/oss-security/2026/09/29/20" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="cve-2026-66082">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-66082 · Apache DolphinScheduler</p>
          <h3>Cross-project authorization bypass in workflow release and schedules</h3>
        </header>
        <p>
          DolphinScheduler checked permissions for the supplied project but did not verify that
          the target workflow or schedule belonged to it. An authenticated user with the required
          permissions in one project could change workflow release and schedule states in another.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Confirmed</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-reported fixed in 3.4.3</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Apache: Moderate (no numeric score) · CISA-ADP: Medium 6.5 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-66082">
          <a href="{{ '/vulnerabilities/cve-2026-66082/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-66082" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-66082" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://www.openwall.com/lists/oss-security/2026/10/08/1" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="cve-2026-66084">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-66084 · Apache DolphinScheduler</p>
          <h3>Cross-project task definition update authorization bypass</h3>
        </header>
        <p>
          DolphinScheduler's task definition update-with-upstream operation checked write permission
          on the supplied project without verifying that the target task definition belonged to it.
          An authenticated user could modify task definitions and upstream dependencies in a project
          they were not authorized to access.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Confirmed</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-reported fixed in 3.4.3</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Apache: Moderate (no numeric score) · CISA-ADP: High 8.1 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-66084">
          <a href="{{ '/vulnerabilities/cve-2026-66084/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-66084" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-66084" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://www.openwall.com/lists/oss-security/2026/10/08/2" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="ghsa-2jhv-482p-4php">
        <header class="vulnerability-record-header" id="cve-2026-82872">
          <p class="vulnerability-identifier">CVE-2026-82872 · ToolJet</p>
          <h3>Cross-workspace ToolJet DB authorization bypass</h3>
        </header>
        <p>
          ToolJet DB checked the caller's role in their current workspace but did not verify that
          table-management requests targeted that same workspace. A workspace admin could create
          or delete tables, and view table metadata, in another workspace.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Accepted</dd></div>
          <div><dt>Remediation</dt><dd>Source-verified in v3.20.207-lts</dd></div>
          <div><dt>CVE</dt><dd>Published · VulnCheck CNA</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>ToolJet GHSA: Moderate 6.8 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for the ToolJet report">
          <a href="{{ '/vulnerabilities/cve-2026-82872/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-82872" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-82872" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-2jhv-482p-4php" target="_blank" rel="noopener noreferrer">Report (GHSA-2jhv-482p-4php) <span aria-hidden="true">↗</span></a>
          <a href="https://www.vulncheck.com/advisories/tooljet-before-3.16.208-cross-workspace-authorization-bypass" target="_blank" rel="noopener noreferrer">VulnCheck advisory <span aria-hidden="true">↗</span></a>
        </nav>
        <p>The CVE identifier follows the official CVE record; severity follows ToolJet's GHSA.</p>
      </article>

      <article class="vulnerability-record" id="tooljet-accepted-outcome">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE pending · ToolJet</p>
          <h3>Vendor-accepted security report</h3>
        </header>
        <p>
          Reported June 30, 2026. Accepted September 2, 2026, with reporter credit. The advisory
          remains private; remediation, fixed-release metadata, CVE assignment, public severity,
          and advisory publication remain pending.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Accepted</dd></div>
          <div><dt>Remediation</dt><dd>Pending</dd></div>
          <div><dt>CVE</dt><dd>Pending</dd></div>
          <div><dt>Disclosure</dt><dd>Advisory pending</dd></div>
          <div><dt>Severity</dt><dd>Pending publication</dd></div>
        </dl>
      </article>

      <article class="vulnerability-record" id="grafana">
        <header class="vulnerability-record-header" id="cve-2026-81841">
          <p class="vulnerability-identifier">CVE-2026-81841 · Grafana</p>
          <h3>Paused shared dashboard access tokens still expose data source configuration</h3>
        </header>
        <p>
          Grafana did not consistently enforce shared-dashboard pause state when returning frontend
          configuration. A holder of a previously valid shared link could continue reading referenced
          data source configuration without signing in, despite normal dashboard access being blocked.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Accepted</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-listed fixes: 12.4.12, 13.0.10, 13.1.7, 13.2.3</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Grafana advisory: Medium 5.3 (CVSS 3.1)</dd></div>
          <div><dt>Bounty</dt><dd>$656</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-81841">
          <a href="{{ '/vulnerabilities/cve-2026-81841/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-81841" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-81841" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://grafana.com/security/security-advisories/cve-2026-81841/" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
          <a href="https://grafana.com/security/hall-of-fame/" target="_blank" rel="noopener noreferrer">Security Hall of Fame <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="authentik">
        <header class="vulnerability-record-header" id="cve-2026-94609">
          <p class="vulnerability-identifier">CVE-2026-94609 · authentik</p>
          <h3>Privilege escalation via delegated group and user management</h3>
        </header>
        <p>
          An account with delegated permission to manage a single group or user could grant
          superuser status to any account or assign an existing role to a group without the required
          permissions. The issue affects deployments that delegate these tasks to non-administrators.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Validated</dd></div>
          <div><dt>Remediation</dt><dd>Vendor-listed patched releases</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>High / 8.8 (CVSS 3.1)</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-94609">
          <a href="{{ '/vulnerabilities/cve-2026-94609/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-94609" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-94609" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="cve-2026-84677">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">CVE-2026-84677 · Jenkins</p>
          <h3>Stored XSS vulnerability in update-center2</h3>
        </header>
        <p>
          update-center2 did not escape plugin-supplied names, descriptions, or version metadata
          when rendering plugin download index pages. An attacker able to provide a plugin for
          hosting could inject script into those pages.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Confirmed</dd></div>
          <div><dt>Remediation</dt><dd>Released in 3.18.4</dd></div>
          <div><dt>CVE</dt><dd>Published</dd></div>
          <div><dt>Disclosure</dt><dd>Published</dd></div>
          <div><dt>Severity</dt><dd>Medium / 5.4</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Public records for CVE-2026-84677">
          <a href="{{ '/vulnerabilities/cve-2026-84677/' | relative_url }}">Technical write-up</a>
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-84677" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-84677" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://www.jenkins.io/security/advisory/2026-09-02/#SECURITY-4038" target="_blank" rel="noopener noreferrer">Vendor advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>

      <article class="vulnerability-record" id="proton">
        <header class="vulnerability-record-header">
          <p class="vulnerability-identifier">Proton</p>
          <h3>Vendor-recognized vulnerability report</h3>
        </header>
        <p>
          Reported a vulnerability to Proton and was listed on its official Security Contributors
          page. Technical details remain private.
        </p>
        <dl class="vulnerability-metadata">
          <div><dt>Vendor</dt><dd>Accepted</dd></div>
          <div><dt>Bounty</dt><dd>USD 200 received</dd></div>
        </dl>
        <nav class="entry-links" aria-label="Proton contributor recognition">
          <a href="https://proton.me/blog/protonmail-security-contributors" target="_blank" rel="noopener noreferrer">Security Contributors <span aria-hidden="true">↗</span></a>
        </nav>
      </article>
    </div>
  </section>

  <section class="selected-vulnerabilities" aria-labelledby="tooljet-public-advisories-title">
    <header class="section-introduction">
      <h2 id="tooljet-public-advisories-title">Additional Published ToolJet Advisories</h2>
      <p>Advisories published November 9, 2026; corresponding CVE records published by VulnCheck on November 26 UTC (November 27 KST). The official CVE records directly reference the reports below and credit <code>owen050724</code> as Reporter. Each finding is included once in the outcome and CVE counts above.</p>
    </header>
    <div class="vulnerability-record-list">
      <article class="vulnerability-record" id="ghsa-69p8-5h7m-23cm">
        <header class="vulnerability-record-header" id="cve-2026-137532">
          <p class="vulnerability-identifier">CVE-2026-137532 · ToolJet</p>
          <h3>Cross-workspace file disclosure</h3>
        </header>
        <p>An authenticated user who knew a target file UUID could read stored file contents from another workspace.</p>
        <nav class="entry-links" aria-label="Public records for CVE-2026-137532">
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-137532" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-137532" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-69p8-5h7m-23cm" target="_blank" rel="noopener noreferrer">Report (GHSA-69p8-5h7m-23cm) <span aria-hidden="true">↗</span></a>
          <a href="https://www.vulncheck.com/advisories/tooljet-before-3.21.96-lts-idor-via-get-api-files-id-endpoint" target="_blank" rel="noopener noreferrer">VulnCheck advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>
      <article class="vulnerability-record" id="ghsa-fh59-qrp9-3r65">
        <header class="vulnerability-record-header" id="cve-2026-137534">
          <p class="vulnerability-identifier">CVE-2026-137534 · ToolJet</p>
          <h3>Workspace secrets exposed through REST query metadata</h3>
        </header>
        <p>A low-privilege user allowed to run an affected REST query could receive plaintext workspace secrets in returned request metadata.</p>
        <nav class="entry-links" aria-label="Public records for CVE-2026-137534">
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-137534" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-137534" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-fh59-qrp9-3r65" target="_blank" rel="noopener noreferrer">Report (GHSA-fh59-qrp9-3r65) <span aria-hidden="true">↗</span></a>
          <a href="https://www.vulncheck.com/advisories/tooljet-before-3.21.96-lts-secret-disclosure-via-rest-query-metadata" target="_blank" rel="noopener noreferrer">VulnCheck advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>
      <article class="vulnerability-record" id="ghsa-6c72-fxvv-xp9f">
        <header class="vulnerability-record-header" id="cve-2026-137535">
          <p class="vulnerability-identifier">CVE-2026-137535 · ToolJet</p>
          <h3>Cross-workspace secret disclosure during OAuth URL generation</h3>
        </header>
        <p>An authenticated user who knew the target workspace/environment IDs and secret name could obtain another workspace's plaintext secret through a generated OAuth URL.</p>
        <nav class="entry-links" aria-label="Public records for CVE-2026-137535">
          <a href="https://nvd.nist.gov/vuln/detail/cve-2026-137535" target="_blank" rel="noopener noreferrer">NVD <span aria-hidden="true">↗</span></a>
          <a href="https://www.cve.org/CVERecord?id=CVE-2026-137535" target="_blank" rel="noopener noreferrer">CVE <span aria-hidden="true">↗</span></a>
          <a href="https://github.com/ToolJet/ToolJet/security/advisories/GHSA-6c72-fxvv-xp9f" target="_blank" rel="noopener noreferrer">Report (GHSA-6c72-fxvv-xp9f) <span aria-hidden="true">↗</span></a>
          <a href="https://www.vulncheck.com/advisories/tooljet-before-3.21.96-lts-secret-disclosure-via-fetch-oauth2-base-url" target="_blank" rel="noopener noreferrer">VulnCheck advisory <span aria-hidden="true">↗</span></a>
        </nav>
      </article>
    </div>
  </section>

  <section class="coordinated-outcomes" aria-labelledby="coordinated-outcomes-title">
    <header class="section-introduction">
      <h2 id="coordinated-outcomes-title">Other Coordinated Outcomes</h2>
      <p>
        Five additional reports were accepted or otherwise confirmed by their vendors. Three have
        numeric reported or vendor-confirmed scores, one
        has a vendor-rated Moderate severity without a numeric score, and one awaits a final vendor
        rating. Product and technical details remain private during coordinated remediation and
        publication.
      </p>
    </header>
    <ul class="aggregate-severity-list" aria-label="Aggregate severity for additional coordinated outcomes">
      <li><span>High</span> <span>7.1</span></li>
      <li><span>Medium</span> <span>6.1</span></li>
      <li><span>Medium</span> <span>5.7</span></li>
      <li><span>Moderate</span> <span>Score not published</span></li>
      <li><span>Vendor rating</span> <span>Pending for one outcome</span></li>
    </ul>
  </section>

  <section class="disclosure-timeline" aria-labelledby="disclosure-timeline-title">
    <header class="section-introduction">
      <h2 id="disclosure-timeline-title">Disclosure Timeline</h2>
      <p>Selected safely identifiable milestones from 2026, shown in reverse chronological order.</p>
    </header>
    <ol class="timeline-list">
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-11-26">November 26 (UTC)</time>
          <span>CVE records published</span>
        </div>
        <div>
          <h3>ToolJet</h3>
          <p>VulnCheck published <a href="{{ '/vulnerabilities/' | relative_url }}#cve-2026-137532">CVE-2026-137532</a>, <a href="{{ '/vulnerabilities/' | relative_url }}#cve-2026-137534">CVE-2026-137534</a>, and <a href="{{ '/vulnerabilities/' | relative_url }}#cve-2026-137535">CVE-2026-137535</a> for the three reports disclosed on November 9.</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-11-09">November 9</time>
          <span>Advisories published</span>
        </div>
        <div>
          <h3>ToolJet</h3>
          <p>Three reports published: cross-workspace file disclosure, REST query metadata secret disclosure, and cross-workspace secret disclosure during OAuth URL generation.</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-10-08">October 8</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-66084 · Apache: Moderate · CISA-ADP: High 8.1 (CVSS 3.1)</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-10-08">October 8</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-66082 · Apache: Moderate · CISA-ADP: Medium 6.5 (CVSS 3.1)</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-29">September 29</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-71897 · Apache: Moderate · CISA-ADP: Medium 4.3 (CVSS 3.1)</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-29">September 29</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Grafana</h3>
          <p>CVE-2026-81841 · Fixes released · Grafana advisory: Medium 5.3 (CVSS 3.1)</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-24">September 24</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-57590 · Remediation verification unresolved</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-09">September 9</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>authentik</h3>
          <p>CVE-2026-94609 · High 8.8</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-02">September 2</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>Jenkins</h3>
          <p>CVE-2026-84677 · Released in 3.18.4 · Medium 5.4</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-02">September 2</time>
          <span>Vendor accepted</span>
        </div>
        <div>
          <h3>ToolJet</h3>
          <p>CVE, remediation, and advisory publication pending</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-09-02">September 2</time>
          <span>Fix release verified</span>
        </div>
        <div>
          <h3>Dify</h3>
          <p>CVE-2026-59210 · Shipped since 1.16.0 · Advisory pending</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-08-28">August 28</time>
          <span>Vendor validated</span>
        </div>
        <div>
          <h3>authentik</h3>
          <p>Original report consolidated · Current status: Advisory published</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-08-26">August 26</time>
          <span>Accepted</span>
        </div>
        <div>
          <h3>Grafana</h3>
          <p>Intigriti: Medium 4.3 · $656 bounty</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-08-07">August 7</time>
          <span>Advisory published</span>
        </div>
        <div>
          <h3>ToolJet</h3>
          <p>GHSA-2jhv-482p-4php · Moderate 6.8</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-08-04">August 4</time>
          <span>Fix released</span>
        </div>
        <div>
          <h3>ToolJet</h3>
          <p>v3.20.207-lts · Remediation source-verified</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-06-29">June 29</time>
          <span>Report submitted</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-57590 · Current status: Published</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-06-29">June 29</time>
          <span>Report submitted</span>
        </div>
        <div>
          <h3>Apache DolphinScheduler</h3>
          <p>CVE-2026-66082 · Current status: Published</p>
        </div>
      </li>
      <li class="timeline-entry">
        <div class="timeline-date">
          <time datetime="2026-05-26">May 26</time>
          <span>Report submitted</span>
        </div>
        <div>
          <h3>Dify</h3>
          <p>CVE-2026-59210 · Current status: Accepted · Shipped since 1.16.0</p>
        </div>
      </li>
    </ol>
  </section>

  <section class="research-coverage" aria-labelledby="research-coverage-title">
    <h2 id="research-coverage-title">Programs &amp; Research Coverage</h2>
    <dl class="research-coverage-list">
      <div>
        <dt>Programs</dt>
        <dd>OSS projects, GitHub Security Advisories, ASF Security, Jenkins Security Jira, Intigriti, HackerOne, and Wordfence</dd>
      </div>
      <div>
        <dt>Research focus</dt>
        <dd>Authorization boundaries, tenant isolation, credential handling, workflow execution, plugin surfaces, and API surfaces</dd>
      </div>
    </dl>
  </section>

  <aside class="disclosure-policy" aria-labelledby="disclosure-policy-title">
    <h2 id="disclosure-policy-title">Disclosure Policy</h2>
    <p>
      Unpublished coordinated cases are limited to status-level summaries explicitly selected for
      disclosure. Technical titles, report IDs, proof-of-concept details, affected endpoints, and
      exploit chains are withheld until the vendor publishes an advisory or explicitly permits
      disclosure.
    </p>
  </aside>
</article>
