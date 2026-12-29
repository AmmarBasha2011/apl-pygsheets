Last updated: 2026-12-04

# مكتبة pygsheets للغة APL

مكتبة pygsheets للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pygsheets`.

## التثبيت

```
عمار مكتبة تحميل pygsheets
```

أو من داخل مشروعك:

```apl
استورد pygsheets
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pygsheets`، فلازم تكون متسطبة:

```
pip install pygsheets
```

## الكلمات اللي بتضيفها

**220 عنصراً عربياً** (الدوال: 215، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيجشيتس_ادريس_ادريس` | `pygsheets.address.Address` | دالة |
| `بيجشيتس_ادريس_جريد_مدى` | `pygsheets.address.GridRange` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_إلى_جسون` | `pygsheets.address.GridRange.to_json` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_إنشاء` | `pygsheets.address.GridRange.create` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_جلب_باونديد_ينديكسيس` | `pygsheets.address.GridRange.get_bounded_indexes` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_ضبط_جسون` | `pygsheets.address.GridRange.set_json` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_ضبط_وركشيت` | `pygsheets.address.GridRange.set_worksheet` | دالة |
| `بيجشيتس_ادريس_جريد_مدى_يحتوي` | `pygsheets.address.GridRange.contains` | دالة |
| `بيجشيتس_اوثوريزاتيون_اوثوريز` | `pygsheets.authorization.authorize` | دالة |
| `بيجشيتس_تشارت_تشارت` | `pygsheets.chart.Chart` | دالة |
| `بيجشيتس_تشارت_تشارت_احذف` | `pygsheets.chart.Chart.delete` | دالة |
| `بيجشيتس_تشارت_تشارت_جلب_جسون` | `pygsheets.chart.Chart.get_json` | دالة |
| `بيجشيتس_تشارت_تشارت_حدّث_تشارت` | `pygsheets.chart.Chart.update_chart` | دالة |
| `بيجشيتس_تشارت_تشارت_ريفريش` | `pygsheets.chart.Chart.refresh` | دالة |
| `بيجشيتس_تشارت_تشارت_ضبط_جسون` | `pygsheets.chart.Chart.set_json` | دالة |
| `بيجشيتس_داتارانج_بروتيكتيد_مدى_بروبيرتيس` | `pygsheets.datarange.ProtectedRangeProperties` | دالة |
| `بيجشيتس_داتارانج_بروتيكتيد_مدى_بروبيرتيس_إلى_جسون` | `pygsheets.datarange.ProtectedRangeProperties.to_json` | دالة |
| `بيجشيتس_داتارانج_بروتيكتيد_مدى_بروبيرتيس_امسح` | `pygsheets.datarange.ProtectedRangeProperties.clear` | دالة |
| `بيجشيتس_داتارانج_بروتيكتيد_مدى_بروبيرتيس_ضبط_جسون` | `pygsheets.datarange.ProtectedRangeProperties.set_json` | دالة |
| `بيجشيتس_داتارانج_بروتيكتيد_مدى_بروبيرتيس_هل_بروتيكتيد` | `pygsheets.datarange.ProtectedRangeProperties.is_protected` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى` | `pygsheets.datarange.DataRange` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_ابلي_فورمات` | `pygsheets.datarange.DataRange.apply_format` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_امسح` | `pygsheets.datarange.DataRange.clear` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_حدّث_بروتيكتيد_مدى` | `pygsheets.datarange.DataRange.update_protected_range` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_حدّث_بورديرس` | `pygsheets.datarange.DataRange.update_borders` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_حدّث_قيم` | `pygsheets.datarange.DataRange.update_values` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_حدّث_ناميد_مدى` | `pygsheets.datarange.DataRange.update_named_range` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_رتّب` | `pygsheets.datarange.DataRange.sort` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_فيتش` | `pygsheets.datarange.DataRange.fetch` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_لينك` | `pygsheets.datarange.DataRange.link` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_ميرج_سيلس` | `pygsheets.datarange.DataRange.merge_cells` | دالة |
| `بيجشيتس_داتارانج_بيانات_مدى_ونلينك` | `pygsheets.datarange.DataRange.unlink` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف` | `pygsheets.drive.DriveAPIWrapper` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_إنشاء_بيرميسيون` | `pygsheets.drive.DriveAPIWrapper.create_permission` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_إنشاء_فولدير` | `pygsheets.drive.DriveAPIWrapper.create_folder` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_احذف` | `pygsheets.drive.DriveAPIWrapper.delete` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_احذف_بيرميسيون` | `pygsheets.drive.DriveAPIWrapper.delete_permission` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_انسخ_ملف` | `pygsheets.drive.DriveAPIWrapper.copy_file` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_جلب_حدّث_وقت` | `pygsheets.drive.DriveAPIWrapper.get_update_time` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_جلب_فولدير_يد` | `pygsheets.drive.DriveAPIWrapper.get_folder_id` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_حدّث_ملف` | `pygsheets.drive.DriveAPIWrapper.update_file` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_ديسابل_تيم_دريف` | `pygsheets.drive.DriveAPIWrapper.disable_team_drive` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_سبريدشيت_ميتاداتا` | `pygsheets.drive.DriveAPIWrapper.spreadsheet_metadata` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_فولدير_ميتاداتا` | `pygsheets.drive.DriveAPIWrapper.folder_metadata` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_قائمة` | `pygsheets.drive.DriveAPIWrapper.list` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_قائمة_بيرميسيونس` | `pygsheets.drive.DriveAPIWrapper.list_permissions` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_موف_ملف` | `pygsheets.drive.DriveAPIWrapper.move_file` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_هل_تيم_دريف` | `pygsheets.drive.DriveAPIWrapper.is_team_drive` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_يكسبورت` | `pygsheets.drive.DriveAPIWrapper.export` | دالة |
| `بيجشيتس_دريف_دريف_API_غلاف_ينابل_تيم_دريف` | `pygsheets.drive.DriveAPIWrapper.enable_team_drive` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا` | `pygsheets.developer_metadata.DeveloperMetadata` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_احذف` | `pygsheets.developer_metadata.DeveloperMetadata.delete` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_جديد` | `pygsheets.developer_metadata.DeveloperMetadata.new` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_حدّث` | `pygsheets.developer_metadata.DeveloperMetadata.update` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_فيتش` | `pygsheets.developer_metadata.DeveloperMetadata.fetch` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_لوكوب_بيانات_صفّي` | `pygsheets.developer_metadata.DeveloperMetadataLookupDataFilter` | دالة |
| `بيجشيتس_ديفيلوبير_ميتاداتا_ديفيلوبير_ميتاداتا_لوكوب_بيانات_صفّي_إلى_جسون` | `pygsheets.developer_metadata.DeveloperMetadataLookupDataFilter.to_json` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت` | `pygsheets.spreadsheet.Spreadsheet` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_أضف_وركشيت` | `pygsheets.spreadsheet.Spreadsheet.add_worksheet` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_إلى_جسون` | `pygsheets.spreadsheet.Spreadsheet.to_json` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_إنشاء_ديفيلوبير_ميتاداتا` | `pygsheets.spreadsheet.Spreadsheet.create_developer_metadata` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_احذف` | `pygsheets.spreadsheet.Spreadsheet.delete` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_احذف_بيرميسيون` | `pygsheets.spreadsheet.Spreadsheet.remove_permission` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_جد` | `pygsheets.spreadsheet.Spreadsheet.find` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_جلب_ديفيلوبير_ميتاداتا` | `pygsheets.spreadsheet.Spreadsheet.get_developer_metadata` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_حدّث_بروبيرتيس` | `pygsheets.spreadsheet.Spreadsheet.update_properties` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_ديل_وركشيت` | `pygsheets.spreadsheet.Spreadsheet.del_worksheet` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_ريبلاك` | `pygsheets.spreadsheet.Spreadsheet.replace` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_شار` | `pygsheets.spreadsheet.Spreadsheet.share` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_فيتش_بروبيرتيس` | `pygsheets.spreadsheet.Spreadsheet.fetch_properties` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_كوستوم_ريكويست` | `pygsheets.spreadsheet.Spreadsheet.custom_request` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_وركشيت` | `pygsheets.spreadsheet.Spreadsheet.worksheet` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_وركشيت_حسب_تيتل` | `pygsheets.spreadsheet.Spreadsheet.worksheet_by_title` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_وركشيتس` | `pygsheets.spreadsheet.Spreadsheet.worksheets` | دالة |
| `بيجشيتس_سبريدشيت_سبريدشيت_يكسبورت` | `pygsheets.spreadsheet.Spreadsheet.export` | دالة |
| `بيجشيتس_سيل_سيل` | `pygsheets.cell.Cell` | دالة |
| `بيجشيتس_سيل_سيل_جلب_جسون` | `pygsheets.cell.Cell.get_json` | دالة |
| `بيجشيتس_سيل_سيل_حدّث` | `pygsheets.cell.Cell.update` | دالة |
| `بيجشيتس_سيل_سيل_ريفريش` | `pygsheets.cell.Cell.refresh` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_جسون` | `pygsheets.cell.Cell.set_json` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_رقم_فورمات` | `pygsheets.cell.Cell.set_number_format` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_فيرتيكال_اليجنمينت` | `pygsheets.cell.Cell.set_vertical_alignment` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_قيمة` | `pygsheets.cell.Cell.set_value` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_نص_روتاتيون` | `pygsheets.cell.Cell.set_text_rotation` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_نص_فورمات` | `pygsheets.cell.Cell.set_text_format` | دالة |
| `بيجشيتس_سيل_سيل_ضبط_هوريزونتال_اليجنمينت` | `pygsheets.cell.Cell.set_horizontal_alignment` | دالة |
| `بيجشيتس_سيل_سيل_فيتش` | `pygsheets.cell.Cell.fetch` | دالة |
| `بيجشيتس_سيل_سيل_لينك` | `pygsheets.cell.Cell.link` | دالة |
| `بيجشيتس_سيل_سيل_نيغباور` | `pygsheets.cell.Cell.neighbour` | دالة |
| `بيجشيتس_سيل_سيل_ونلينك` | `pygsheets.cell.Cell.unlink` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف` | `pygsheets.sheet.SheetAPIWrapper` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_إنشاء` | `pygsheets.sheet.SheetAPIWrapper.create` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_باتش_حدّث` | `pygsheets.sheet.SheetAPIWrapper.batch_update` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_جلب` | `pygsheets.sheet.SheetAPIWrapper.get` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_حدّث_شيت_بروبيرتيس_ريكويست` | `pygsheets.sheet.SheetAPIWrapper.update_sheet_properties_request` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ديفيلوبير_ميتاداتا_إنشاء` | `pygsheets.sheet.SheetAPIWrapper.developer_metadata_create` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ديفيلوبير_ميتاداتا_احذف` | `pygsheets.sheet.SheetAPIWrapper.developer_metadata_delete` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ديفيلوبير_ميتاداتا_جلب` | `pygsheets.sheet.SheetAPIWrapper.developer_metadata_get` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ديفيلوبير_ميتاداتا_حدّث` | `pygsheets.sheet.SheetAPIWrapper.developer_metadata_update` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ديفيلوبير_ميتاداتا_سيرتش` | `pygsheets.sheet.SheetAPIWrapper.developer_metadata_search` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_شغّل_باتش` | `pygsheets.sheet.SheetAPIWrapper.run_batch` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_شيتس_انسخ_إلى` | `pygsheets.sheet.SheetAPIWrapper.sheets_copy_to` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_ضبط_باتش_نمط` | `pygsheets.sheet.SheetAPIWrapper.set_batch_mode` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_ألحق` | `pygsheets.sheet.SheetAPIWrapper.values_append` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_باتش_امسح` | `pygsheets.sheet.SheetAPIWrapper.values_batch_clear` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_باتش_جلب` | `pygsheets.sheet.SheetAPIWrapper.values_batch_get` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_باتش_حدّث` | `pygsheets.sheet.SheetAPIWrapper.values_batch_update` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_باتش_حدّث_حسب_بيانات_صفّي` | `pygsheets.sheet.SheetAPIWrapper.values_batch_update_by_data_filter` | دالة |
| `بيجشيتس_شيت_شيت_API_غلاف_قيم_جلب` | `pygsheets.sheet.SheetAPIWrapper.values_get` | دالة |
| `بيجشيتس_كلينت_كلينت` | `pygsheets.client.Client` | دالة |
| `بيجشيتس_كلينت_كلينت_إنشاء` | `pygsheets.client.Client.create` | دالة |
| `بيجشيتس_كلينت_كلينت_افتح` | `pygsheets.client.Client.open` | دالة |
| `بيجشيتس_كلينت_كلينت_افتح_اس_جسون` | `pygsheets.client.Client.open_as_json` | دالة |
| `بيجشيتس_كلينت_كلينت_افتح_حسب_مفتاح` | `pygsheets.client.Client.open_by_key` | دالة |
| `بيجشيتس_كلينت_كلينت_افتح_حسب_ورل` | `pygsheets.client.Client.open_by_url` | دالة |
| `بيجشيتس_كلينت_كلينت_افتح_كل` | `pygsheets.client.Client.open_all` | دالة |
| `بيجشيتس_كلينت_كلينت_جلب_مدى` | `pygsheets.client.Client.get_range` | دالة |
| `بيجشيتس_كلينت_كلينت_سبريدشيت_تيتليس` | `pygsheets.client.Client.spreadsheet_titles` | دالة |
| `بيجشيتس_كلينت_كلينت_سبريدشيت_يدس` | `pygsheets.client.Client.spreadsheet_ids` | دالة |
| `بيجشيتس_كلينت_كلينت_شغّل_باتش` | `pygsheets.client.Client.run_batch` | دالة |
| `بيجشيتس_كلينت_كلينت_ضبط_باتش_نمط` | `pygsheets.client.Client.set_batch_mode` | دالة |
| `بيجشيتس_كوستوم_أنواع_تاريخ_وقت_ريندير_خيار` | `pygsheets.custom_types.DateTimeRenderOption` | دالة |
| `بيجشيتس_كوستوم_أنواع_تشارت_نوع` | `pygsheets.custom_types.ChartType` | دالة |
| `بيجشيتس_كوستوم_أنواع_فورمات_نوع` | `pygsheets.custom_types.FormatType` | دالة |
| `بيجشيتس_كوستوم_أنواع_فيرتيكال_اليجنمينت` | `pygsheets.custom_types.VerticalAlignment` | دالة |
| `بيجشيتس_كوستوم_أنواع_قيمة_ريندير_خيار` | `pygsheets.custom_types.ValueRenderOption` | دالة |
| `بيجشيتس_كوستوم_أنواع_هوريزونتال_اليجنمينت` | `pygsheets.custom_types.HorizontalAlignment` | دالة |
| `بيجشيتس_كوستوم_أنواع_ورك_شيت_بروبيرتي` | `pygsheets.custom_types.WorkSheetProperty` | دالة |
| `بيجشيتس_كوستوم_أنواع_يكسبورت_نوع` | `pygsheets.custom_types.ExportType` | دالة |
| `بيجشيتس_وتيلس_الو_جريدرانج` | `pygsheets.utils.allow_gridrange` | دالة |
| `بيجشيتس_وتيلس_باتشابل` | `pygsheets.utils.batchable` | دالة |
| `بيجشيتس_وتيلس_جلب_بولين_شرط` | `pygsheets.utils.get_boolean_condition` | دالة |
| `بيجشيتس_وتيلس_جلب_كولور_ستيل` | `pygsheets.utils.get_color_style` | دالة |
| `بيجشيتس_وتيلس_فورمات_ادر` | `pygsheets.utils.format_addr` | دالة |
| `بيجشيتس_وتيلس_فورمات_كولور` | `pygsheets.utils.format_color` | دالة |
| `بيجشيتس_وتيلس_فولماتش` | `pygsheets.utils.fullmatch` | دالة |
| `بيجشيتس_وتيلس_فينديتيم` | `pygsheets.utils.finditem` | دالة |
| `بيجشيتس_وتيلس_نوميريسيس` | `pygsheets.utils.numericise` | دالة |
| `بيجشيتس_وتيلس_نوميريسيس_كل` | `pygsheets.utils.numericise_all` | دالة |
| `بيجشيتس_وتيلس_هل_رقم` | `pygsheets.utils.is_number` | دالة |
| `بيجشيتس_وركشيت_وركشيت` | `pygsheets.worksheet.Worksheet` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أدرج_روس` | `pygsheets.worksheet.Worksheet.insert_rows` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أدرج_كولس` | `pygsheets.worksheet.Worksheet.insert_cols` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أضف_تشارت` | `pygsheets.worksheet.Worksheet.add_chart` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أضف_روس` | `pygsheets.worksheet.Worksheet.add_rows` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أضف_كولس` | `pygsheets.worksheet.Worksheet.add_cols` | دالة |
| `بيجشيتس_وركشيت_وركشيت_أضف_كونديتيونال_فورماتينج` | `pygsheets.worksheet.Worksheet.add_conditional_formatting` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ألحق_تابل` | `pygsheets.worksheet.Worksheet.append_table` | دالة |
| `بيجشيتس_وركشيت_وركشيت_إنشاء_بروتيكتيد_مدى` | `pygsheets.worksheet.Worksheet.create_protected_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_إنشاء_ديفيلوبير_ميتاداتا` | `pygsheets.worksheet.Worksheet.create_developer_metadata` | دالة |
| `بيجشيتس_وركشيت_وركشيت_إنشاء_ناميد_مدى` | `pygsheets.worksheet.Worksheet.create_named_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ابلي_فورمات` | `pygsheets.worksheet.Worksheet.apply_format` | دالة |
| `بيجشيتس_وركشيت_وركشيت_احذف_بروتيكتيد_مدى` | `pygsheets.worksheet.Worksheet.remove_protected_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_احذف_روس` | `pygsheets.worksheet.Worksheet.delete_rows` | دالة |
| `بيجشيتس_وركشيت_وركشيت_احذف_كولس` | `pygsheets.worksheet.Worksheet.delete_cols` | دالة |
| `بيجشيتس_وركشيت_وركشيت_احذف_ناميد_مدى` | `pygsheets.worksheet.Worksheet.delete_named_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ادجوست_رو_هيغت` | `pygsheets.worksheet.Worksheet.adjust_row_height` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ادجوست_كولومن_ويدث` | `pygsheets.worksheet.Worksheet.adjust_column_width` | دالة |
| `بيجشيتس_وركشيت_وركشيت_امسح` | `pygsheets.worksheet.Worksheet.clear` | دالة |
| `بيجشيتس_وركشيت_وركشيت_امسح_باسيك_صفّي` | `pygsheets.worksheet.Worksheet.clear_basic_filter` | دالة |
| `بيجشيتس_وركشيت_وركشيت_انسخ_إلى` | `pygsheets.worksheet.Worksheet.copy_to` | دالة |
| `بيجشيتس_وركشيت_وركشيت_تزامن` | `pygsheets.worksheet.Worksheet.sync` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جد` | `pygsheets.worksheet.Worksheet.find` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_اس_دف` | `pygsheets.worksheet.Worksheet.get_as_df` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_بروتيكتيد_رانجيس` | `pygsheets.worksheet.Worksheet.get_protected_ranges` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_تشارتس` | `pygsheets.worksheet.Worksheet.get_charts` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_جريدرانج` | `pygsheets.worksheet.Worksheet.get_gridrange` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_ديفيلوبير_ميتاداتا` | `pygsheets.worksheet.Worksheet.get_developer_metadata` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_رو` | `pygsheets.worksheet.Worksheet.get_row` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_قيم` | `pygsheets.worksheet.Worksheet.get_values` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_قيم_باتش` | `pygsheets.worksheet.Worksheet.get_values_batch` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_قيمة` | `pygsheets.worksheet.Worksheet.get_value` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_كل_ريكوردس` | `pygsheets.worksheet.Worksheet.get_all_records` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_كل_قيم` | `pygsheets.worksheet.Worksheet.get_all_values` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_كول` | `pygsheets.worksheet.Worksheet.get_col` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_ناميد_رانجيس` | `pygsheets.worksheet.Worksheet.get_named_ranges` | دالة |
| `بيجشيتس_وركشيت_وركشيت_جلب_ناميد_مدى` | `pygsheets.worksheet.Worksheet.get_named_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_ديمينسيونس_فيسيبيليتي` | `pygsheets.worksheet.Worksheet.update_dimensions_visibility` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_رو` | `pygsheets.worksheet.Worksheet.update_row` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_سيل` | `pygsheets.worksheet.Worksheet.update_cell` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_سيلس` | `pygsheets.worksheet.Worksheet.update_cells` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_سيلس_بروب` | `pygsheets.worksheet.Worksheet.update_cells_prop` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_قيم` | `pygsheets.worksheet.Worksheet.update_values` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_قيم_باتش` | `pygsheets.worksheet.Worksheet.update_values_batch` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_قيمة` | `pygsheets.worksheet.Worksheet.update_value` | دالة |
| `بيجشيتس_وركشيت_وركشيت_حدّث_كول` | `pygsheets.worksheet.Worksheet.update_col` | دالة |
| `بيجشيتس_وركشيت_وركشيت_رتّب_مدى` | `pygsheets.worksheet.Worksheet.sort_range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ريبلاك` | `pygsheets.worksheet.Worksheet.replace` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ريسيز` | `pygsheets.worksheet.Worksheet.resize` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ريفريش` | `pygsheets.worksheet.Worksheet.refresh` | دالة |
| `بيجشيتس_وركشيت_وركشيت_سيل` | `pygsheets.worksheet.Worksheet.cell` | دالة |
| `بيجشيتس_وركشيت_وركشيت_شو_ديمينسيونس` | `pygsheets.worksheet.Worksheet.show_dimensions` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ضبط_باسيك_صفّي` | `pygsheets.worksheet.Worksheet.set_basic_filter` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ضبط_بيانات_فاليداتيون` | `pygsheets.worksheet.Worksheet.set_data_validation` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ضبط_داتافرام` | `pygsheets.worksheet.Worksheet.set_dataframe` | دالة |
| `بيجشيتس_وركشيت_وركشيت_لينك` | `pygsheets.worksheet.Worksheet.link` | دالة |
| `بيجشيتس_وركشيت_وركشيت_مدى` | `pygsheets.worksheet.Worksheet.range` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ميرج_سيلس` | `pygsheets.worksheet.Worksheet.merge_cells` | دالة |
| `بيجشيتس_وركشيت_وركشيت_هيد_ديمينسيونس` | `pygsheets.worksheet.Worksheet.hide_dimensions` | دالة |
| `بيجشيتس_وركشيت_وركشيت_ونلينك` | `pygsheets.worksheet.Worksheet.unlink` | دالة |
| `بيجشيتس_وركشيت_وركشيت_يكسبورت` | `pygsheets.worksheet.Worksheet.export` | دالة |
| `بيجشيتس_يكسيبتيونس_اوثينتيكاتيون_خطأ` | `pygsheets.exceptions.AuthenticationError` | دالة |
| `بيجشيتس_يكسيبتيونس_بي_جشيتس_استثناء` | `pygsheets.exceptions.PyGsheetsException` | دالة |
| `بيجشيتس_يكسيبتيونس_تيم_دريف_نوت_فاوند` | `pygsheets.exceptions.TeamDriveNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_ريكويست_خطأ` | `pygsheets.exceptions.RequestError` | دالة |
| `بيجشيتس_يكسيبتيونس_سبريدشيت_نوت_فاوند` | `pygsheets.exceptions.SpreadsheetNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_سيل_نوت_فاوند` | `pygsheets.exceptions.CellNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_فولدير_نوت_فاوند` | `pygsheets.exceptions.FolderNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_كانوت_احذف_ونير_خطأ` | `pygsheets.exceptions.CannotRemoveOwnerError` | دالة |
| `بيجشيتس_يكسيبتيونس_مدى_نوت_فاوند` | `pygsheets.exceptions.RangeNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_نو_فاليد_ورل_مفتاح_فاوند` | `pygsheets.exceptions.NoValidUrlKeyFound` | دالة |
| `بيجشيتس_يكسيبتيونس_وركشيت_نوت_فاوند` | `pygsheets.exceptions.WorksheetNotFound` | دالة |
| `بيجشيتس_يكسيبتيونس_ينفاليد_ارجومينت_قيمة` | `pygsheets.exceptions.InvalidArgumentValue` | دالة |
| `بيجشيتس_يكسيبتيونس_ينفاليد_وسير` | `pygsheets.exceptions.InvalidUser` | دالة |
| `بيجشيتس_يكسيبتيونس_ينكوريكت_سيل_لابيل` | `pygsheets.exceptions.IncorrectCellLabel` | دالة |
| `بيجشيتس_دريف_ديسكوفيري_سيرفيك_URL` | `pygsheets.drive.DISCOVERY_SERVICE_URL` | ثابت |
| `بيجشيتس_دريف_فيلدس_TO_تضمين` | `pygsheets.drive.FIELDS_TO_INCLUDE` | ثابت |
| `بيجشيتس_شيت_جوجل_SHEET_CELL_وبداتيس_LIMIT` | `pygsheets.sheet.GOOGLE_SHEET_CELL_UPDATES_LIMIT` | ثابت |
| `بيجشيتس_شيت_ديسكوفيري_سيرفيك_URL` | `pygsheets.sheet.DISCOVERY_SERVICE_URL` | ثابت |
| `بيجشيتس_كلينت_جوجل_SHEET_CELL_وبداتيس_LIMIT` | `pygsheets.client.GOOGLE_SHEET_CELL_UPDATES_LIMIT` | ثابت |
