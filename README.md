# Quiz PTS

Application de quiz en ligne : cours, questions, réponses et suivi de la progression.

## Fonctionnalités

- Cours et questions
- Réponses des utilisateurs
- Suivi des quiz terminés

## Technologies

Django, SQLite

## Lancer le projet en local

```bash
git clone https://github.com/YannickMagayane/syst-me-de-quiz-avec-python.git
cd syst-me-de-quiz-avec-python/quiz
python3 -m venv .venv && source .venv/bin/activate
pip install django  # aucune liste de dépendances dans le dépôt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Organisation du code

- `quiz/`

## Auteur

**Yannick Magayane**, ingénieur logiciel et data scientist à Lubumbashi (RD Congo)

- E-mail : [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn : [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub : [YannickMagayane](https://github.com/YannickMagayane)
