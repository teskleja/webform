Cara automate ke google sheets
Gunakan ini:


"function doPost(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    const data = JSON.parse(e.postData.contents);

    sheet.appendRow([
      new Date(),
      data.name || "",
      data.email || "",
      data.message || ""
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ status: "success" }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: "error" }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}"

Klik:
Deploy → New Deployment
Type: Web App
Settingnya:
Execute as → Me
Who has access → Anyone

__________________________

🔗 6. Copy URL

Setelah deploy, kamu akan dapat URL seperti:

https://script.google.com/macros/s/AKfycbxxxxxxx/exec

Paste ke HTML kamu di sini:

const scriptURL = "URL_KAMU";
