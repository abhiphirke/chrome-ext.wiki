{
  "manifest_version": 2,
  "name": "My Cool Extension",
  "version": "0.1",
  "background": {
    "scripts": ["jquery-2.2.4.min.js", "background.js"]
  },
  "content_scripts": [{
    "matches": ["http://www.ragalahari.com/*", "http://www.idlebrain.com/*"],
    "js": ["jquery-2.2.4.min.js", "content.js"]
  }],
  "browser_action": {
  },
  "permissions": [
      "tabs",
      "notifications",
      "http://*/",
      "https://*/"
  ]
}
