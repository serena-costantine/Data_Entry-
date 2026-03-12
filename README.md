# Data Entry & Excel Viewer Application

A Python-based desktop application for data entry and Excel file viewing, built with Tkinter and openpyxl.

## Features

### Data Entry Module (`Data_Entry.py`)
- User-friendly GUI form for data collection
- Fields include:
  - Full Name
  - Contact Number
  - Age
  - Gender (dropdown selection)
  - Address (multi-line text)
- Automatic Excel file creation and management
- Data validation and success notifications
- Clear form functionality
- Data stored in `Backened_data.xlsx`

### Excel Viewer Module (`main.py`)
- Browse and open any Excel file (.xlsx)
- Display data in an organized table view
- Interactive TreeView interface
- Support for viewing multiple Excel files

## Prerequisites

Make sure you have Python 3.x installed on your system.

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. Install required dependencies:
```bash
pip install openpyxl xlrd pandas numpy
```

## Usage

### Running the Data Entry Form
```bash
python Data_Entry.py
```
- Fill in the form fields
- Click submit to save data
- Use the clear button to reset the form

### Running the Excel Viewer
```bash
python main.py
```
- Click the "Open" button
- Select an Excel file (.xlsx)
- View the data in the table

## Dependencies

- `tkinter` - GUI framework (included with Python)
- `openpyxl` - Excel file manipulation
- `xlrd` - Reading Excel files
- `pandas` - Data handling
- `numpy` - Numerical operations

## File Structure

```
.
├── Data_Entry.py       # Data entry form application
├── main.py            # Excel viewer application
├── Backened_data.xlsx # Auto-generated data storage (created on first run)
└── README.md          # Project documentation
```

## Author

Serena Costantine

## Future Enhancements

- [ ] Add data editing capabilities
- [ ] Implement search and filter functionality
- [ ] Export data to different formats (CSV, PDF)
- [ ] Add data validation rules
- [ ] Implement database integration
- [ ] Add user authentication
