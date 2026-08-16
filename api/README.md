# API

Python scripts that consume the JSONPlaceholder REST API
(`https://jsonplaceholder.typicode.com/`) to read employee TODO list data
and export it to CSV / JSON.

## Files

- `0-gather_data_from_an_API.py` — prints an employee's TODO progress
  (`./0-gather_data_from_an_API.py <employee_id>`)
- `1-export_to_CSV.py` — exports an employee's tasks to `<employee_id>.csv`
- `2-export_to_JSON.py` — exports an employee's tasks to `<employee_id>.json`
- `3-dictionary_of_list_of_dictionaries.py` — exports every employee's
  tasks to `todo_all_employees.json` (no arguments needed)

## Requirements

- Python 3
- `requests` module (`pip install requests`)