# Exercise 7: Read and Extract Text from PDF

## Aim
To extract text from a PDF document and save it to a `.txt` file using UiPath.

## Algorithm
1. Start the workflow.
2. Read text from `SampleDocument.pdf` using `Read PDF Text` into `pdfText`.
3. Write `pdfText` to `ExtractedText.txt` using `Write Text File`.
4. Display a confirmation message.
5. Stop.

## Procedure
1. Create project `Ex07_ReadPDF`.
2. Install **UiPath.PDF.Activities** via **Manage Packages**.
3. Add **Read PDF Text**:
   - File Name: `"SampleDocument.pdf"`
   - Range: `"All"`
   - Output Text: `pdfText`
4. Add **Write Text File**:
   - Text: `pdfText`
   - Write to filename: `"ExtractedText.txt"`
5. Add a **Message Box**: `"PDF text extracted and saved!"`.
6. Run the workflow.

## Output
`ExtractedText.txt` is generated containing the extracted text from `SampleDocument.pdf`.

## Result
Thus, text was successfully extracted from the PDF file and saved to a text file.
