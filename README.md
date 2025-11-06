# Narvar Track URL Generator

A simple HTML-based tool to generate Narvar tracking URLs with all the required and optional parameters as specified in the Narvar Track URL Guide.

## Features

- **User-friendly form** with clearly marked required, important, and recommended fields
- **Real-time validation** for required fields
- **Automatic URL generation** following Narvar's URL structure
- **Copy to clipboard** functionality
- **Test URL** button to open generated URLs in a new tab
- **Input formatting** for zip codes, country codes, and service codes
- **Responsive design** that works on desktop and mobile

## Field Categories

The form organizes fields based on Narvar's requirements:

- **✅ Required** - Hard requirement, page will not load without these values
  - Retailer Name
  - Carrier
  - Tracking Number(s)

- **🚨 Important** - Required for common use-cases, may result in loss of functionality
  - Order Number
  - Locale
  - Destination Zip Code
  - Service Code

- **💡 Recommended** - Strongly recommended, greatly enhances user experience
  - Origin Zip Code
  - Origin Country
  - Destination Country
  - Order Date
  - Ship Date
  - Promise Date

## URL Structure

The generated URLs follow this format:
```
https://[retailerName].narvar.com/[retailerName]/tracking/[carrier]?tracking_numbers=[trackingnumber]&[additional_parameters]
```

## Usage

1. Open `index.html` in your web browser
2. Fill in the required fields (marked with ✅)
3. Add any important or recommended fields as needed
4. Click "Generate URL" to create your Narvar tracking URL
5. Use "Copy to Clipboard" to copy the URL
6. Use "Test URL" to verify the URL works correctly

## Example

**Input:**
- Retailer Name: peninsulatrading
- Carrier: fedex
- Tracking Numbers: 61234567890
- Service: E1
- Origin Zip: 94401
- Destination Zip: 94404
- Order Number: A12345

**Generated URL:**
```
https://peninsulatrading.narvar.com/peninsulatrading/tracking/fedex?tracking_numbers=61234567890&order_number=A12345&dzip=94404&service=E1&ozip=94401
```

## Browser Compatibility

This tool works in all modern browsers and requires no additional dependencies or server setup. Simply open the HTML file in any web browser to use.

## Validation and Testing

The tool includes:
- Required field validation
- Automatic formatting for zip codes, country codes, and service codes
- Date field handling with ISO-8601 conversion
- URL encoding for special characters
- Direct testing capability with the "Test URL" button

## Files

- `index.html` - Main application file (standalone, no dependencies)
- `README.md` - This documentation file
