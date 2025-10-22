# SEC Entity Common Stock Shares Outstanding Viewer

This single-file web application allows you to view the maximum and minimum common stock shares outstanding for a given SEC CIK (Central Index Key) since the fiscal year 2020.

## Features

- **Dynamic Data Fetching**: Fetches company common stock shares outstanding data directly from the SEC's XBRL API.
- **Filtering**: Filters data for fiscal years (`fy`) greater than 2020 and includes valid numeric values (`val`).
- **Max/Min Calculation**: Identifies and displays the maximum and minimum shares outstanding within the filtered dataset, along with their respective fiscal years.
- **Responsive Design**: Built with Tailwind CSS, ensuring a clean and responsive layout across various devices.
- **Dynamic CIK Input**: Supports loading data for different CIKs via URL parameters.

## How to Run

1.  **Save the file**: Save the content of `index.html` into a file named `index.html`.
2.  **Open in Browser**: Open `index.html` using any modern web browser.

### Initial Load

By default, the application will load data for **CF Industries (CIK: 0001324404)**.

### Dynamic CIK Loading

To view data for a different company, append a `?CIK=` parameter to the URL in your browser's address bar. For example:

`file:///path/to/your/index.html?CIK=0001018724`

(Replace `0001018724` with any valid 10-digit CIK).

The page will update with the new company's data without a full reload.

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: For all styling and responsive design.
-   **JavaScript (ES6+)**: For fetching, processing, and rendering data dynamically.
-   **SEC XBRL API**: Data source for common stock shares outstanding.
-   **allorigins.win**: A public CORS proxy used for fetching data from the SEC API when a non-default CIK is provided via URL parameter, to circumvent potential CORS issues in a client-side environment.

## User-Agent Policy

Per SEC guidance, a descriptive `User-Agent` header (`SEC-XBRL-Data-Fetcher user@example.com`) is used for direct requests to the SEC API. When using the CORS proxy for dynamic CIKs, the User-Agent header might not be forwarded by the proxy, but the application attempts to set it where applicable.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
