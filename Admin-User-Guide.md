# Admin User Guide

## Overview

This guide provides comprehensive instructions for administrators to manage schools, programs, and data in the AI School Recommendation App. The admin interface allows you to add, edit, delete, and bulk upload educational institutions and their programs.

## Table of Contents

1. [Accessing Admin Panel](#accessing-admin-panel)
2. [Dashboard Overview](#dashboard-overview)
3. [Schools Management](#schools-management)
4. [Programs Management](#programs-management)
5. [CSV Bulk Upload](#csv-bulk-upload)
6. [Data Management](#data-management)
7. [Troubleshooting](#troubleshooting)

## Accessing Admin Panel

### Prerequisites
- Admin account with proper permissions
- Access to the application URL
- Valid login credentials

### Login Process
1. Navigate to the application login page
2. Enter your admin credentials
3. Upon successful login, you'll be redirected to the admin dashboard

## Dashboard Overview

The admin dashboard provides a centralized view of all system components:

- **Schools Management**: Add, edit, and manage educational institutions
- **Programs Management**: Manage academic programs and their details
- **CSV Upload**: Bulk import data from CSV files
- **User Management**: Manage admin and user accounts
- **Categories & Careers**: Organize programs by categories and career paths

## Schools Management

### Adding a New School

1. Navigate to **Admin → Schools**
2. Fill in the **Add New School** form with required information:

#### Required Fields
- **School Name**: Full name of the institution
- **Type**: Select from dropdown (Public, Private, Art & Design, Community College)
- **Region**: Geographic region (United States, United Kingdom, Canada, Europe, Asia, Australia, Other)

#### Optional Fields
- **Abbreviation**: Short form of the school name
- **Location**: City, State format
- **Year Founded**: Range 1000-2025
- **QS Ranking**: Positive integer (1-2000)
- **Website URL**: Official school website

3. Click **Add School** to save

### Editing Schools

1. In the schools list, click **Edit** next to any school
2. Modify the information in the popup form
3. Click **Update School** to save changes

### Deleting Schools

1. Click **Delete** next to the school you want to remove
2. Confirm the deletion in the popup dialog
3. **Warning**: This action cannot be undone

## Programs Management

### Adding a New Program

1. Navigate to **Admin → Programs**
2. Fill in the comprehensive program form:

#### Required Fields
- **Program Name**: Full name of the program
- **School**: Select from existing schools
- **Degree**: Bachelor, Master, PhD, Associate, Certificate, or Diploma

#### Program Details
- **Duration**: Years (0.5-8.0, step 0.5)
- **Credits**: Total credits (1-200)
- **Delivery Method**: Onsite, Online, Hybrid, or Flexible
- **Schedule Type**: Full-time, Part-time, or Flexible
- **Location**: If different from school location
- **Start Date**: Program start date
- **STEM Designated**: Checkbox for STEM programs
- **Website URL**: Program-specific website

#### Financial Information
- **Currency**: e.g., USD, EUR
- **Total Tuition**: Non-negative integer
- **Add-ons**: JSON format for scholarships and special features

#### Admission Requirements
- **IELTS Score**: 0.0-9.0 (step 0.5)
- **TOEFL Score**: 0-120
- **GRE Score**: 260-340
- **Minimum GPA**: 0.00-4.00
- **Letters of Recommendation**: 0-10
- **Application Fee**: Non-negative integer
- **Application Deadline**: Date
- **Other Tests**: e.g., GMAT, SAT
- **Application Difficulty**: SSR, SR, R, or N
- **Requirements**: Personal statement, portfolio, CV checkboxes

3. Click **Add Program** to save

### Managing Programs

- **Edit**: Click Edit to modify program details
- **Delete**: Remove programs (with confirmation)
- **View**: Programs are sorted by creation time (newest first)

## CSV Bulk Upload

### Overview

The CSV upload feature allows you to import multiple schools and programs at once, with comprehensive validation and duplicate detection.

### Accessing CSV Upload

1. Navigate to **Admin → CSV Upload**
2. You'll see two upload sections: Schools and Programs

### Schools CSV Format

#### Required Columns
- `name` - School name (required)
- `type` - School type (required)
- `region` - Geographic region (required)

#### Optional Columns
- `initial` - School abbreviation
- `location` - City, State format
- `year_founded` - Number (1000-2025)
- `qs_ranking` - Positive integer (1-2000)
- `website_url` - Valid URL

#### Valid Values
- **Type**: Public, Private, Art & Design, Community College
- **Region**: United States, United Kingdom, Canada, Europe, Asia, Australia, Other

#### Example Schools CSV
```csv
name,initial,type,region,location,year_founded,qs_ranking,website_url
Massachusetts Institute of Technology,MIT,Private,United States,Cambridge MA,1861,1,https://web.mit.edu
Stanford University,Stanford,Private,United States,Stanford CA,1885,2,https://stanford.edu
```

### Programs CSV Format

#### Required Columns
- `name` - Program name (required)
- `school_id` - UUID of existing school (required)
- `degree` - Degree type (required)

#### Optional Columns
- `initial` - Program abbreviation
- `description` - Program description
- `website_url` - Program website
- `duration_years` - Number (0.5-8.0)
- `credits` - Non-negative integer
- `delivery_method` - Onsite, Online, Hybrid, Flexible
- `schedule_type` - Full-time, Part-time, Flexible
- `location` - Program location
- `start_date` - YYYY-MM-DD format
- `is_stem` - true/false, 1/0, Y/N, y/n
- `add_ons` - Valid JSON string
- `application_difficulty` - SSR, SR, R, N
- `difficulty_description` - Text description
- `currency` - e.g., USD, EUR
- `total_tuition` - Non-negative integer
- `ielts_score` - 0.0-9.0
- `toefl_score` - 0-120
- `gre_score` - 260-340
- `min_gpa` - 0.00-4.00
- `other_tests` - Text
- `requires_personal_statement` - true/false, 1/0, Y/N, y/n
- `requires_portfolio` - true/false, 1/0, Y/N, y/n
- `requires_cv` - true/false, 1/0, Y/N, y/n
- `letters_of_recommendation` - Non-negative integer
- `application_fee` - Non-negative integer
- `application_deadline` - YYYY-MM-DD format

#### Example Programs CSV
```csv
name,school_id,degree,duration_years,delivery_method,schedule_type,is_stem,currency,total_tuition
Computer Science,123e4567-e89b-12d3-a456-426614174000,Master,2,Onsite,Full-time,true,USD,50000
Data Science,123e4567-e89b-12d3-a456-426614174000,Master,1.5,Hybrid,Full-time,true,USD,45000
```

### Upload Process

1. **Prepare Your CSV**: Ensure it follows the required format
2. **Select File**: Click "Choose File" and select your CSV
3. **Upload**: Click "Upload" to process the file
4. **Review Results**: Check the upload summary for:
   - Successfully uploaded count
   - Errors (with row numbers and descriptions)
   - Duplicates skipped
   - Validation errors

### Validation Features

#### Automatic Validation
- **Required Fields**: Ensures all mandatory fields are present
- **Data Types**: Validates numbers, dates, and boolean values
- **Enum Values**: Checks against predefined lists
- **Range Validation**: Ensures values are within acceptable ranges
- **JSON Format**: Validates add_ons JSON structure

#### Duplicate Detection
- **Schools**: Checks for exact name or initial matches
- **Programs**: Checks for name + school_id combinations
- **Skip Logic**: Duplicates are automatically skipped with clear reporting

#### Error Handling
- **Row-by-Row Processing**: Errors in one row don't stop the entire upload
- **Detailed Error Messages**: Specific descriptions of what went wrong
- **Row Numbers**: Easy identification of problematic data

### Upload Results

After upload, you'll see a summary showing:
- ✅ **Successfully uploaded**: Number of records added
- ❌ **Errors**: Number of records with validation errors
- 🔄 **Duplicates skipped**: Number of existing records found
- 📊 **Total processed**: Total rows in the CSV

## Data Management

### Sorting and Organization

- **Default Sort**: All lists are sorted by creation time (newest first)
- **Search**: Use the search bar to find specific schools or programs
- **Filtering**: Advanced filtering options available in the interface

### Data Integrity

- **Referential Integrity**: Programs must reference existing schools
- **Validation**: All data is validated before saving
- **Audit Trail**: Creation and modification times are tracked

## Troubleshooting

### Common Issues

#### CSV Upload Errors
- **"Invalid school type"**: Ensure type matches exactly (Public, Private, Art & Design, Community College)
- **"Invalid region"**: Check region spelling and case
- **"Invalid degree"**: Use exact values (Bachelor, Master, PhD, Associate, Certificate, Diploma)
- **"Invalid JSON format"**: Check add_ons JSON syntax
- **"School ID not found"**: Ensure school_id exists in the schools table

#### Data Validation
- **"Year founded out of range"**: Use years between 1000-2025
- **"QS ranking must be positive"**: Use positive integers only
- **"Invalid score range"**: Check IELTS (0-9), TOEFL (0-120), GRE (260-340), GPA (0-4)

#### Duplicate Detection
- **"Duplicate school found"**: School name or initial already exists
- **"Duplicate program found"**: Program name already exists for this school

### Best Practices

1. **Test with Small Files**: Start with a few records to test your format
2. **Check School IDs**: Ensure all program school_id values exist
3. **Validate Data**: Double-check your data before uploading
4. **Use Templates**: Start with the provided example CSVs
5. **Review Results**: Always check the upload summary for errors

### Getting Help

If you encounter issues not covered in this guide:
1. Check the error messages in the upload results
2. Verify your CSV format matches the examples
3. Ensure all required fields are present
4. Contact the development team with specific error details

## Quick Reference

### CSV Upload Templates

#### Schools CSV Template
```csv
name,initial,type,region,location,year_founded,qs_ranking,website_url
Massachusetts Institute of Technology,MIT,Private,United States,Cambridge MA,1861,1,https://web.mit.edu
Stanford University,Stanford,Private,United States,Stanford CA,1885,2,https://stanford.edu
```

#### Programs CSV Template
```csv
name,school_id,degree,duration_years,delivery_method,schedule_type,is_stem,currency,total_tuition
Computer Science,123e4567-e89b-12d3-a456-426614174000,Master,2,Onsite,Full-time,true,USD,50000
Data Science,123e4567-e89b-12d3-a456-426614174000,Master,1.5,Hybrid,Full-time,true,USD,45000
```

### Required Fields Summary

**Schools:**
- `name` (required)
- `type` (required) 
- `region` (required)

**Programs:**
- `name` (required)
- `school_id` (required) - Must be valid UUID from schools table
- `degree` (required)

### Valid Values Quick Reference

| Field | Valid Values |
|-------|-------------|
| **School Types** | Public, Private, Art & Design, Community College |
| **Regions** | United States, United Kingdom, Canada, Europe, Asia, Australia, Other |
| **Degrees** | Bachelor, Master, PhD, Associate, Certificate, Diploma |
| **Delivery Methods** | Onsite, Online, Hybrid, Flexible |
| **Schedule Types** | Full-time, Part-time, Flexible |
| **Application Difficulty** | SSR, SR, R, N |

### Validation Rules Summary

| Field | Range/Format |
|-------|-------------|
| **Year Founded** | 1000-2025 |
| **QS Ranking** | 1-2000 |
| **Duration** | 0.5-8.0 years |
| **Credits** | 1-200 |
| **IELTS Score** | 0.0-9.0 |
| **TOEFL Score** | 0-120 |
| **GRE Score** | 260-340 |
| **GPA** | 0.00-4.00 |
| **Letters of Recommendation** | 0-10 |
| **Boolean Values** | true/false, 1/0, Y/N, y/n (case insensitive) |
| **Date Format** | YYYY-MM-DD (e.g., 2024-01-15) |
| **JSON Format** | Valid JSON for add_ons field |

### Common Errors & Solutions

| Error | Solution |
|-------|----------|
| "Invalid school type" | Use exact values: Public, Private, Art & Design, Community College |
| "School ID not found" | Ensure school_id exists in schools table |
| "Invalid JSON format" | Check add_ons JSON syntax |
| "Year founded out of range" | Use years between 1000-2025 |
| "Duplicate school found" | School name or initial already exists |
| "Duplicate program found" | Program name already exists for this school |

### Upload Process Checklist

1. **Prepare CSV** → Follow format requirements
2. **Select File** → Choose .csv file
3. **Upload** → Click upload button
4. **Review Results** → Check success/error counts
5. **Fix Errors** → Update CSV and re-upload if needed

### Best Practices Tips

- ✅ Test with small files first
- ✅ Check all school_id values exist
- ✅ Use provided templates as starting point
- ✅ Review upload results carefully
- ✅ Keep backup of original data

### File Format Requirements

- **File Type**: .csv
- **Encoding**: UTF-8
- **Headers**: First row must contain column names
- **Separator**: Comma (,)
- **Quotes**: Use double quotes for values containing commas
- **Boolean Values**: true/false, 1/0, Y/N, y/n (case insensitive)

---
