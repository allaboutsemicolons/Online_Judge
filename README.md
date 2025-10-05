# Online Judge System

A comprehensive online judge platform for C/C++ programming practice and contests.

## Features

- **Code Evaluation**: C, C++, Python support
- **Contest System**: Timed programming contests
- **User Management**: Registration, profiles, statistics
- **Problem Management**: Categories, difficulties, test cases
- **Real-time Updates**: AJAX-powered submission tracking

## Railway Deployment

1. Push to GitHub
2. Connect Railway to your repository
3. Set environment variables:
   ```
   SECRET_KEY=your-secret-key
   DEBUG=False
   ```
4. Deploy automatically

## Local Development

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Tech Stack

- Django 4.2.7
- PostgreSQL (Railway)
- Tailwind CSS + DaisyUI
- WhiteNoise for static files