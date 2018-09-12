def create_excel(local_csv_file, local_workbook, local_title):
    # create an Excel workbook given a CSV file and a Sheet name
    wb = Workbook(write_only=False)
    ws_report = wb.active
    ws_report.title = local_title
    # Open the csv read only.
    with open(local_csv_file) as f:
        report_file = csv.reader(f)
        fields = "" #Make variable persist outside for loop
        for line in report_file:
            ws_report.append(line)
        # Format the header
        header_font = Font(bold=True)
        for cell in ws_report['1:1']:
            cell.font = header_font
        # Set the filter for the first row, dynamically size width
        letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
        width = len(fields) -1
        if width > 30:
            width = 30 #Only auto filter 26 columns max
        col = letters[width]
        ws_report.auto_filter.ref = "A1:" + col + "1"
        # Freeze the first row
        ws_report.freeze_panes = 'A2'
        wb.save(local_workbook)