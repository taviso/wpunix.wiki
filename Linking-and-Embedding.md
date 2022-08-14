You can use the *Link* feature in WordPerfect to include ranges from your [Lotus 1-2-3](https://github.com/taviso/123elf#lotus-1-2-3-for-linux) worksheets in your documents. For example, you might want to include a table of results in a research paper, or an itemized list of expenses in an invoice.

Lotus 1-2-3 is a powerful spreadsheet application for the UNIX terminal, with a similar focus on efficiency and automation as WordPerfect. The two applications work together quite well.

# Linking

To create a link between a worksheet and a document, press <kbd>Ctrl</kbd>+<kbd>F5</kbd>, and select *Spreadsheet*.

> Tip: In the screenshots below, I am using [GNU screen](https://en.wikipedia.org/wiki/GNU_Screen) to have WordPerfect and Lotus 1-2-3 open simultaneously, allowing me to switch quickly between them.

![image](https://user-images.githubusercontent.com/123814/184551458-9f4b7361-3fa5-43d2-ac6d-2621c97c684d.png)

Use the *Create Link* screen, to choose the filename and the range you want to import.

> Tip: You can use <kbd>F5</kbd> at the filename prompt to list your files, choose `*.wk3` to only include worksheets!

Select *Perform Link* when the settings are correct, and your data will appear in your document.

![image](https://user-images.githubusercontent.com/123814/184550964-8dc96b45-2d58-4eee-a797-620b28909e37.png)

## Updating

You can continue to update your worksheet with new data or results, and the linked data can be updated automatically.

![image](https://user-images.githubusercontent.com/123814/184550976-eb255112-1bca-432c-9420-8ab8dd9b5250.png)

To perform an update, press <kbd>Ctrl</kbd>+<kbd>F5</kbd> and select *Update All Links* from the *Link Options* screen.

# Tables

Ranges can also be linked as tables, allowing you to control the formatting more precisely.

![datalink](https://user-images.githubusercontent.com/123814/184551386-2412724d-aca5-4d32-ad57-32333c298f8c.gif)

