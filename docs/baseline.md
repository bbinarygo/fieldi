# XLSForm Baselines (Question Types) - Official Reference

| Question type                  | Answer input |
|--------------------------------|--------------|
| integer                        | Integer (i.e., whole number) input. |
| decimal                        | Decimal input. |
| range                          | Range input (including rating) |
| text                           | Free text response. |
| select_one [options]           | Multiple choice question; only one answer can be selected. |
| select_multiple [options]      | Multiple choice question; multiple answers can be selected. |
| select_one_from_file [file]    | Multiple choice from file; only one answer can be selected. |
| select_multiple_from_file [file] | Multiple choice from file; multiple answers can be selected. |
| rank [options]                 | Rank question; order a list. |
| note                           | Display a note on the screen, takes no input. |
| geopoint                       | Collect a single GPS coordinate. |
| geotrace                       | Record a line of two or more GPS coordinates. |
| geoshape                       | Record a polygon of multiple GPS coordinates. |
| date                           | Date input. |
| time                           | Time input. |
| dateTime                       | Accepts a date and a time input. |
| image                          | Take a picture or upload an image file. |
| audio                          | Take an audio recording or upload an audio file. |
| background-audio               | Audio is recorded in the background while filling the form. |
| video                          | Take a video recording or upload a video file. |
| file                           | Generic file input (txt, pdf, xls, xlsx, doc, docx, rtf, zip) |
| barcode                        | Scan a barcode… |
| calculate                      | Perform a calculation. |
| acknowledge                    | Acknowledgement prompt… |
| hidden                         | A field with no associated UI element… |
| xml-external                   | Adds a reference to an external XML data file |

*Source: [Official XLSForm specification](https://xlsform.org/en/#question-types)*