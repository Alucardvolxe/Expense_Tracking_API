# Expense Tracking API

A REST API for recording expenses by category and summarising spending by month and year.

## Features
- Sign up and log in with token authentication
- Create, view, update and delete expenses and categories
- Filter expenses by name, category, amount and date
- Monthly and yearly totals per category

## Technologies Used
Python 3.13, Django, Django REST Framework, django-filter, SQLite

## Endpoints (under `/api/`)
| Path | Purpose |
|---|---|
| `signup`, `login` | Get a token |
| `expenses/` | List your expenses |
| `expense/create` | Add an expense |
| `expense/detail/<id>/` | View, update, delete |
| `categories/`, `category/create`, `category/<id>/` | Categories |
| `expense/summary/month`, `expense/summary/year` | Totals |

## Concepts Practised
- Aggregation with `annotate` and `Sum`
- FilterSets for query parameters
- Token authentication and per-user querysets

## Setup
```bash
pipenv install
pipenv run python manage.py migrate
pipenv run python manage.py runserver
```
Send `Authorization: Token <token>` with requests.

## Things I Would Do Differently
- Require login on the summary endpoints and limit them to the signed-in user
- Set the expense and category owner on the server
- Fix the summary category filter and empty-result handling
- Load secrets from the environment and write tests
