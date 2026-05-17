---
name: chrome-health-check
description > 
  Quickly checks whether the Chrome DevTools Protocol (CDP) connection is working and reports the
  status. Use when the user says "is chrome connected?", "check chrome", "chrome status", "test
  chrome", "is chrome reachable", or any variation of wanting to know if Chrome is reachable via
  remote debugging port 9222 before running any browser-based work (Lighthouse, screenshots, page
  automation, console checks, network tracing). Also use proactively before running Chrome
  automation tasks if there's any doubt the connection is live, or when any chrome_* tool returns
  "Chrome is not reachable". Covers two connection types: (1) the DevTools Protocol (chrome_*
  tools via port 9222) and (2) the Claude in Chrome extension bridge. If the DevTools port fix
  fails to resolve, also check the extension bridge (account mismatch).
