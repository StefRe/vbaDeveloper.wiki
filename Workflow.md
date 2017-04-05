# Workflow

## xls* --> git
- unzip
- convert `xl\vbaProject.bin` to `*.bas` / `*.cls` / `*.frm` + `*.frx` (binary)
- ignore `xl\printerSettings\printerSettings1.bin` (1 .. 999), [see also here](https://support.microsoft.com/en-us/help/829766/mailbox-and-other-printer-specific-settings-are-saved-with-an-excel-file)
- binaries: `xl\activeX\activeX1.bin` (1 .. 999)  
    `xl\embeddings\oleObject1.bin` (1 .. 999)  
    `xl\attachedToolbars.bin  `  
- commit ...




