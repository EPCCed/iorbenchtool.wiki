
In order to create a custom Excel template, some things must be done first:
1. Microsoft Office Open XLM SDK and Microsoft Office Open XLM Productivity Tool must be installed. You can get both from this [link](https://www.microsoft.com/en-us/download/details.aspx?id=30425).
1. An Excel document has to be created, as this will be the template. There are some conditions that must be followed when designing the template.
   + The template function is to create charts, other use could work but is un-tested.
   + The template can only have 1 sheet, and this must be the one that is created by default. Renaming the sheet is allowed and recommended as this will help to identify some data in later steps (in the report, the sheet name will not be conserved).
   + The parsed data will be writen from A25 to E25 and below rows. The first row (the 25th) is the header of the data.
   + By default, the data table is as follows:
     | Particpant Tasks | Writes Bandwidth mean | Writes Bandwidth StdDev | Reads Bandwidth mean | Reads Bandwidth StdDev |
     |------------------|-----------------------|-------------------------|----------------------|------------------------|
     |       data       |          data         |           data          |         data         |          data          |
     |         :        |           :           |            :            |           :          |            :           |
     |       data       |          data         |           data          |         data         |          data          |
   + If more data is needed, the source code must be modifed (`/src/parser/ExcelParser.cs::ExcelParser` and `/src/parser/ExcelParser.cs::TaskInfo`).
   + Create the chart with real data, and then, replace said data with placeholders (-1 is recommended).
1. Once everything is as liking, save the Excel file and open it with the Microsoft Office Open XLM Productivity Tool.
1. On the **Document Explorer** view, expand `/xl/workbook.xml` then click on `/xl/worksheets/sheet1.xml`. Now, click on the **Reflect Code** button at the top. The code generated is the template, but it needs some minor modifications in order to work as a template.
   1. Copy all the reflected code (the code generated on the step before) into a file named **Template.cs** (name can be changed, not the extension).
   1. Open the template file with a text editor. [Notepad++](https://notepad-plus-plus.org/) is recommended.
   1. Where there is `public class GeneratedClass`, change it for `internal class GeneratedClass: parser.IGenerated`.
   1. Create a Property after the first left curly brace. Add in a blank line `private string Sheet;`.
   1. Modify `public void CreateWorksheetPart(WorksheetPart part)` into `public void CreateWorksheetPart(WorksheetPart part, string sheet)`
   1. After the first curly brace after the line modified in the previous step, add `Sheet = sheet;`
   1. Finally, use the search function of the text editor (usually Ctrl + F) and repace all the appearances of the sheet name (could be modified during step 2) with `{Sheet}`.
      + ex. A sheet named **Benchmark Test Report** will apperar as `"\'Benchmark Test Report\'!$B$25";` and similar during the length of the reflected code. All its appearances have to be `"\'{Sheet}\'!$B$25";`
   1. The template file can now be saved and used with the IOR parsing tool.
