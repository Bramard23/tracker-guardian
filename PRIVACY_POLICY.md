# Privacy Policy for Tracker Guardian

## Introduction

Tracker Guardian is a Chrome extension designed to help users identify and monitor cookies and trackers on websites they visit. We take your privacy seriously and have designed this extension with privacy as a core principle.

This Privacy Policy explains how Tracker Guardian handles data and what information is collected, stored, or transmitted when you use the extension.

## Data Collection and Usage

### What We Collect

**Tracker Guardian does not collect, store, or transmit any personal data or browsing history to external servers.**

The extension operates entirely locally on your device and processes the following information:

1. **Website URLs**: The extension needs to know the URL of the website you're visiting to detect trackers on that specific site.

2. **Cookies and Storage Data**: The extension analyzes cookies, localStorage, and sessionStorage data on websites you visit to identify tracking technologies.

3. **Network Requests**: The extension monitors network requests made by websites to identify tracking scripts and services.

4. **Consent Interactions**: The extension detects when you interact with consent banners to differentiate between trackers loaded before and after consent.

### How Data is Used

All data processed by Tracker Guardian is:

1. **Processed Locally**: All analysis happens directly on your device.

2. **Temporarily Stored**: Data is stored only in your browser's local storage and is cleared when you close the tab or browser.

3. **Never Transmitted**: No data is ever sent to our servers or any third parties.

4. **Used Only for Detection**: Data is used solely to identify and categorize trackers on the websites you visit.

## Data Storage

Tracker Guardian stores the following data locally in your browser:

1. **Detected Trackers**: Information about trackers found on websites you visit.

2. **Consent Status**: Whether consent has been given on a particular website.

3. **Extension Settings**: Your preferences for how the extension operates.

This data is stored using Chrome's `storage.local` API, which means:

- It is only accessible by the Tracker Guardian extension
- It is not synced across your devices
- It is automatically cleared when you uninstall the extension

## Permissions

Tracker Guardian requires the following permissions:

- `webRequest`: To monitor network requests for tracker detection
- `cookies`: To access and analyze cookies for tracker identification
- `storage`: To store detected tracker data locally
- `tabs`: To access the URL of the current tab
- `scripting`: To inject content scripts for DOM analysis
- `activeTab`: To access the active tab for tracker detection
- `<all_urls>`: To monitor trackers across all websites you visit

These permissions are used solely for the purpose of tracker detection and analysis, and not for collecting any personal data.

## Third-Party Services

Tracker Guardian does not use any third-party services, analytics, or tracking. The extension operates completely independently and does not share any data with external services.

## Data Security

Since all data processing happens locally on your device and no data is transmitted externally, the security risk is minimal. The extension follows Chrome's security model for extensions, which isolates extension data from websites and other extensions.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on the Chrome Web Store page and updating the version number of the extension.

## Contact Us

If you have any questions about this Privacy Policy or Tracker Guardian's privacy practices, please contact us by opening an issue on our GitHub repository.

## Effective Date

This Privacy Policy is effective as of August 21, 2025.

---

By using Tracker Guardian, you agree to the terms outlined in this Privacy Policy.

