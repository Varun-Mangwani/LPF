# Ledger Personal Finance (LPF)

```{=html}
<p align="center">
```
`<strong>`{=html}A personal finance dashboard designed to make money
management easier to understand.`</strong>`{=html} `<br />`{=html} Track
financial activity, review your position, and get a clearer picture of
your finances in one place.
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<a href="https://lpf-five.vercel.app/dashboard">`{=html}Live
Demo`</a>`{=html} ·
`<a href="https://github.com/Varun-Mangwani/LPF">`{=html}Source
Code`</a>`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## Overview

**Ledger Personal Finance (LPF)** is a personal finance web application
project focused on bringing financial information into a clear,
accessible dashboard experience.

The project is intended to help users view and manage their personal
financial activity through a single interface. Rather than relying on
scattered notes or manually reviewing transactions, users can work with
their financial information in an organized application.

> **Try it:** [Open the live Ledger Personal Finance
> demo](https://lpf-five.vercel.app/dashboard)

## Project Goals

-   Make personal financial information easier to review.
-   Present financial data through a clear dashboard interface.
-   Provide a foundation for useful financial analysis and smarter
    money-management features.
-   Explore the development of a full-stack application with an AI
    integration layer.

## Core Experience

The application is presented as a personal finance dashboard. Its
overall focus includes:

-   **Financial overview:** a central place to review personal finance
    information.
-   **Organized financial records:** a structured experience for working
    with financial data.
-   **Dashboard-first design:** important information is presented in a
    visual interface.
-   **Extensible foundation:** the project can be developed further with
    deeper analytics and intelligent assistance.

*Note: The exact features available may vary between the live demo and
the current source-code version.*

## Technology

The project uses a modern web-development stack:

  Layer                 Technology
  --------------------- -----------------------------
  Frontend              React
  Backend               Python, FastAPI
  Data validation       Pydantic
  Database              SQLite
  AI integration        Python-based AI integration
  Development tooling   Node.js and npm
  Deployment            Vercel (live demo)

## Live Demo

Explore the deployed application:

**<https://lpf-five.vercel.app/dashboard>**

The live demo is provided for trying the application in a browser. The
repository is the source of truth for the code and local setup.

## Run Locally

### Prerequisites

Make sure you have the following installed:

-   [Node.js](https://nodejs.org/) (which includes npm)
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/Varun-Mangwani/LPF.git
```

### 2. Open the project directory

``` bash
cd LPF
```

### 3. Install dependencies

``` bash
npm install
```

This installs the packages listed in the project's package configuration
and creates the local `node_modules` directory.

**Why isn't `node_modules` on GitHub?** It contains installed
dependencies and is normally excluded from version control. Developers
can recreate it by running `npm install`.

### 4. Start the development server

``` bash
npm run dev
```

Open the local address printed in your terminal (often
`http://localhost:5173` for Vite projects).

> If the repository's frontend is inside a subdirectory, change into
> that directory before running the npm commands.

## Repository

-   **GitHub:**
    [Varun-Mangwani/LPF](https://github.com/Varun-Mangwani/LPF)
-   **Live application:**
    [lpf-five.vercel.app/dashboard](https://lpf-five.vercel.app/dashboard)

## Development Notes

-   Do not commit `node_modules`.
-   Keep environment files and secrets out of version control.
-   If the project uses environment variables, provide a safe
    `.env.example` containing placeholder values rather than real
    credentials.
-   Keep dependencies reproducible by committing the appropriate package
    lock file (for example, `package-lock.json`).

## Future Scope

Potential areas for future development include:

-   More detailed spending and income analytics.
-   Budget planning and category-wise expense insights.
-   Transaction search, filtering, and reporting.
-   Financial summaries and personalized insights.
-   Expanded AI-powered assistance for understanding financial activity.
-   Improved data security, validation, and account management.

## Contributing

Suggestions, bug reports, and improvements are welcome. You can open an
issue or submit a pull request through the GitHub repository.

1.  Fork the repository.
2.  Create a feature branch.
3.  Make and test your changes.
4.  Submit a pull request with a clear description.

## Author

**Varun Mangwani**

-   GitHub: [@Varun-Mangwani](https://github.com/Varun-Mangwani)

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Ledger Personal
Finance`</strong>`{=html}`<br />`{=html} Making personal finance easier
to understand.
```{=html}
</p>
```
