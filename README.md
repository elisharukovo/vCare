# Vcare

Disease prediction prototype using fuzzy logic.

[![PHP](https://img.shields.io/badge/PHP-7.4-blue)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Overview

A web-based system that accepts symptom input from a user and predicts possible conditions using a fuzzy logic inference engine. Built as an academic prototype to demonstrate fuzzy logic applied to healthcare diagnostics.

---

## Features

- Symptom submission via web interface
- Fuzzy logic engine that returns possible conditions with confidence levels
- Expandable rule base for adding symptoms and diseases
- Admin panel for managing rules and prediction thresholds

---

## Screenshots

| Home | Symptom Input | Prediction |
|------|---------------|------------|
| ![Home](screenshots/home.png) | ![Symptom Input](screenshots/symptom_input.png) | ![Prediction](screenshots/prediction.png) |

---

## Setup

1. Clone the repository
   ```bash
   git clone https://github.com/elisharukovo/vcare.git
   ```

2. Import the database
   ```
   diseasedb.sql
   ```

3. Configure `config.php` with your database credentials

4. Start a local server (XAMPP or similar) and open
   ```
   http://localhost/vcare
   ```

---

## Roadmap

- More disease rules for broader coverage
- Mobile-friendly interface
- Export prediction reports

---

## License

MIT
