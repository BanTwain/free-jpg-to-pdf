<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JPG to PDF Converter</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f0f2f5;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding: 50px 0;
  }
  .converter {
    background: #fff;
    padding: 30px 40px;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    width: 400px;
    text-align: center;
  }
  .header-img {
    width: 120px;
    margin-bottom: 20px;
  }
  h1 {
    font-size: 24px;
    margin-bottom: 20px;
  }
  #dropZone {
    border: 2px dashed #007bff;
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 20px;
    cursor: pointer;
    transition: background 0.3s;
  }
  #dropZone.hover { background: #e0f0ff; }
  input[type="file"] { display: none; }
  #preview { display: flex; flex-wrap: wrap; justify-content: center; margin-bottom: 15px; }
  .thumb {
    width: 60px; height: 60px; object-fit: cover;
    margin: 5px; border-radius: 6px; border: 1px solid #ddd;
    cursor: pointer; position: relative;
  }
  .thumb::after {
    content: '×';
    position: absolute; top: -6px; right: -6px;
    background: red; color: white; font-weight: bold;
    border-radius: 50%; width: 18px; height: 18px;
    display: flex; justify-content: center; align-items: center; font-size: 12px;
  }
  select, button {
    padding: 8px 12px; border-radius: 8px; border: 1px solid #ccc;
    font-size: 14px; margin-bottom: 10px; width: 100%; box-sizing: border-box;
  }
  button { background: #28a745; color: #fff; border: none; cursor: pointer; }
  button:disabled { background: #aaa; cursor: not-allowed; }
  .footer { margin-top: 20px; text-align: center; font-size: 14px; color: #555; }
  .footer a { color: #007bff; text-decoration: none; }
</style>
</head>
<body>
<div class="converter">
  <img src="data:image/png;base64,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" class="header-img" alt="Logo">
  <h1>JPG → PDF Converter</h1>
  <div id="dropZone">Przeciągnij pliki tutaj lub kliknij</div>
  <input type="file" id="fileInput" multiple accept="image/jpeg, image/jpg"/>
  <div id="preview"></div>
  <select id="pageSize">
    <option value="a3">A3 (297×420mm)</option>
    <option value="a4" selected>A4 (210×297mm)</option>
    <option value="a5">A5 (148×210mm)</option>
    <option value="letter">Letter (216×279mm)</option>
  </select>
  <button id="convertBtn" disabled>Konwertuj do PDF</button>
  <div class="footer">
    Jeśli doceniasz moją pracę i opcję darmowej konwersji, możesz mnie wesprzeć: 
    <a href="https://pomagam.pl/6afwf7" target="_blank">wesprzyj mnie</a>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
const dropZone = document.getElementById('dropZone');
const fileInput = document.getElementById('fileInput');
const preview = document.getElementById('preview');
const convertBtn = document.getElementById('convertBtn');
const pageSize = document.getElementById('pageSize');

let files = [];

function updatePreview() {
  preview.innerHTML = '';
  files.forEach((file, index) => {
    const img = document.createElement('img');
    img.classList.add('thumb');
    img.src = URL.createObjectURL(file);
    img.title = 'Kliknij aby usunąć';
    img.addEventListener('click', () => {
      files.splice(index, 1);
      updatePreview();
    });
    preview.appendChild(img);
  });
  convertBtn.disabled = files.length === 0;
}

dropZone.addEventListener('click', () => fileInput.click());
dropZone.addEventListener('dragover', e => { e.preventDefault(); dropZone.classList.add('hover'); });
dropZone.addEventListener('dragleave', e => dropZone.classList.remove('hover'));
dropZone.addEventListener('drop', e => {
  e.preventDefault();
  dropZone.classList.remove('hover');
  const droppedFiles = Array.from(e.dataTransfer.files).filter(f => f.type.startsWith('image/'));
  files.push(...droppedFiles);
  updatePreview();
});
fileInput.addEventListener('change', e => { files.push(...Array.from(e.target.files)); updatePreview(); });

convertBtn.addEventListener('click', async () => {
  if (files.length === 0) return;
  const { jsPDF } = window.jspdf;
  const pdf = new jsPDF({
    unit: 'mm',
    format: pageSize.value
  });

  for (let i = 0; i < files.length; i++) {
    const img = await new Promise(resolve => {
      const reader = new FileReader();
      reader.onload = e => resolve(e.target.result);
      reader.readAsDataURL(files[i]);
    });
    if (i > 0) pdf.addPage();
    const width = pdf.internal.pageSize.getWidth();
    const height = pdf.internal.pageSize.getHeight();
    pdf.addImage(img, 'JPEG', 0, 0, width, height);
  }
  pdf.save('converted.pdf');
});
</script>
</body>
</html>
