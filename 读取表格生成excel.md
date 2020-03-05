```   
public static void parseAllTables(File file) throws Exception {
        File excelFile = new File(file.getAbsolutePath() + ".xls");
        try (InputStream is = new FileInputStream(file);FileOutputStream fileOut = new FileOutputStream(excelFile)) {
            XWPFDocument xdoc = new XWPFDocument(is);
            // 获取所有表格
            List<XWPFTable> tables = xdoc.getTables();
            if (null != tables && tables.size() > 0) {
                HSSFWorkbook workbook = exportTables(tables);
                workbook.write(fileOut);
            }
            System.out.println("export tables to excel "+ excelFile.getAbsolutePath()+" successfully.");
        }
    }

    /**
     * 导出所有表格到excel
     *
     * @param tableElements
     * @return HSSFWorkbook
     */
    public static HSSFWorkbook exportTables(List<XWPFTable> tableElements) {
        HSSFWorkbook workbook = new HSSFWorkbook();
        HSSFSheet sheet = workbook.createSheet("tables");

        int rowOffset = 0;  //行偏移量
        for (int tableIdx = 0; tableIdx < tableElements.size(); tableIdx++) {

            XWPFTable tableElement = tableElements.get(tableIdx);
            List<Set<Integer>> usedColumns = Lists.newArrayList(); //记录已被占用的列

            List<XWPFTableRow> rows = tableElement.getRows();

            for (int rowIdx = 0; rowIdx < rows.size(); rowIdx++) {
                XWPFTableRow row = rows.get(rowIdx);

                int colOffset = 0;   //列偏移量
                Set<Integer> thisRowUsedColumns = CollectionUtils.isNotEmpty(usedColumns) ? usedColumns.remove(0) : Sets.newHashSet(); //本行被占用的列
                //创建excel一行
                HSSFRow hssfRow = sheet.createRow(rowIdx + rowOffset);
                for (int colIdx = 0; colIdx < row.getTableCells().size(); colIdx++) {
                    XWPFTableCell cell = row.getCell(colIdx);

//                    XWPFTableCell.XWPFVertAlign verticalAlignment = cell.getVerticalAlignment();
                    while (thisRowUsedColumns.contains(colIdx + colOffset)) {
                        //如果列已被占用，增加列偏移量
                        colOffset++;
                    }
                    hssfRow.createCell(colIdx + colOffset).setCellValue(cell.getText());
//                    colOffset += cell.getColSpan() - 1;
                }
            }
            //表格之间留两行空白
            rowOffset += tableElement.getRows().size() + 2;
        }
        return workbook;
    }
```