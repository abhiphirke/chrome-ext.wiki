// content.js

$('a:has(img)').click(function (event) {
  event.preventDefault();
  // send message to background
  chrome.runtime.sendMessage({
    "message": "open_new_tab",
    "url": his.href
  });
});
