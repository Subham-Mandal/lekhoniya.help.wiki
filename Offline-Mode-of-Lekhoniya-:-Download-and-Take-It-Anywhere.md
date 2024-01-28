# Offline Mode of Lekhoniya : Download and Take It Anywhere

## Introduction

Enable offline capabilities with the **Offline Mode Enabler** script, a creation by the ingenious developer **Subham Mandal**. Seamlessly integrated into the web application **Lekhoniya**, this script, associated with the brand name **onessssweb**, empowers users to download and carry their content anywhere.

## Overview

### Download HTML Content

The `offline` function encapsulates the ability to download the HTML content of the editable span. Users can specify a name for the file, and the content will be saved as an HTML file.

```javascript
function offline() {
    // ... (existing code)

    let content = document.getElementById("editableSpan").outerHTML;
    let name = document.getElementById("name").value;

    let blob = new Blob([content], { type: "text/html" });

    let url = URL.createObjectURL(blob);

    var link = document.createElement("a");
    link.href = url;
    link.download = name + ".html";

    document.body.appendChild(link);
    link.click();

    document.body.removeChild(link);
    URL.revokeObjectURL(url);
}
```

## Usage Instructions

1. **Download Content**: Fill in the desired file name in the designated field and trigger the `offline` function. The content of the editable span will be saved as an HTML file.

## Conclusion

**Offline Mode Enabler**, a creation by the innovative **Subham Mandal**, adds a layer of flexibility to **Lekhoniya**. Seamlessly integrated with the brand name **onessssweb**, this script allows users to take their content offline, providing convenience and accessibility.

Feel free to connect with Subham Mandal for any inquiries, suggestions, or enhancements related to this script. Download and take your content anywhere with the offline mode magic of **Lekhoniya**!