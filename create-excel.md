def create_excel(local_csv_file, local_workbook, local_title):<br>
    # create an Excel workbook given a CSV file and a Sheet name<br>
    wb = Workbook(write_only=False)<br>
    ws_report = wb.active<br>
    ws_report.title = local_title<br>
    # Open the csv read only.<br>
    with open(local_csv_file) as f:<br>
        report_file = csv.reader(f)<br>
        fields = "" #Make variable persist outside for loop<br>
        for line in report_file:<br>
            ws_report.append(line)<br>
        # Format the header<br>
        header_font = Font(bold=True)<br>
        for cell in ws_report['1:1']:<br>
            cell.font = header_font<br>
        # Set the filter for the first row, dynamically size width<br>
        letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"<br>
        width = len(fields) -1<br>
        if width > 30:<br>
            width = 30 #Only auto filter 26 columns max<br>
        col = letters[width]<br>
        ws_report.auto_filter.ref = "A1:" + col + "1"<br>
        # Freeze the first row<br>
        ws_report.freeze_panes = 'A2'<br>
        wb.save(local_workbook)<br>