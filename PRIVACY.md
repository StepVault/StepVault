# StepVault — Privacy Policy                                                                                                                                                                                                        
  
  _Last updated: May 7, 2026_                                                                                                                                                                                                         
                  
  StepVault is a Chrome extension that records the user's interactions on                                                                                                                                                             
  web pages and produces step-by-step guides. This document describes what
  data the extension handles and how it is used.                                                                                                                                                                                      
                  
  ## What StepVault stores on your device                                                                                                                                                                                             
  
  When you click **Start Recording**, the extension stores in your browser's                                                                                                                                                          
  local storage (`chrome.storage.local`) on your own machine:
                                                                                                                                                                                                                                      
  - The URL, page title, and timestamp of each step
  - A screenshot of the active tab at the moment of each step                                                                                                                                                                         
  - Your clicks, the values you typed (excluding passwords — see below),                                                                                                                                                              
    form submissions, and page navigations                                                                                                                                                                                            
  - Editor metadata you create (titles, descriptions, callouts, annotations)                                                                                                                                                          
                                                                                                                                                                                                                                      
  ## Where the data goes                                                                                                                                                                                                              
                                                                                                                                                                                                                                      
  **Nowhere.** StepVault makes no outbound network requests of any kind. It                                                                                                                                                           
  has no server, no analytics, no telemetry, and no cloud storage. Your
  recordings remain on your device until you choose to export them as a                                                                                                                                                               
  file (PDF, Word, HTML, Markdown, or JSON).
                                                                                                                                                                                                                                      
  ## What is *not* collected
  - No personally identifiable information, account credentials, financial
    data, health data, location data, or contacts are collected by the
    extension itself.

  ## User-controlled sensitive content

  Because StepVault captures whatever is on screen during a recording, the
  resulting screenshots or step values may contain information that is
  sensitive to you (e.g. names visible on a dashboard, an email address you
  typed into a non-password field). You start and stop recording manually,
  and you can review, redact, hide, or delete any step before exporting.
  The annotation tools include a blur brush for that purpose.

  ## Data sharing

  StepVault does not sell, share, or transfer any user data to any third
  party. There is no recipient — the extension does not communicate with a
  backend.

  ## Data retention and deletion

  Recordings remain in `chrome.storage.local` until you delete the guide
  from the StepVault viewer or uninstall the extension. Uninstalling
  clears all stored data.

  ## Permissions explained

  - `activeTab`, `tabs`, `scripting`, `host_permissions: <all_urls>` —
    needed to inject the recorder into the tab you choose to record and to
    capture screenshots and navigation events.
  - `storage`, `unlimitedStorage` — needed to keep your screenshots and
    guides locally; screenshots stored as data URIs can exceed the default
    5 MB local-storage quota.

  ## Contact

  Questions or concerns: stepvault.support@gmail.com

