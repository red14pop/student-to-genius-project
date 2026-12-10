# student-to-genius-project
git clone https://github.com
cd student-to-genius-project

# Создаём папки и пустые файлы .gitkeep, чтобы Git увидел пустые директории
mkdir src data assets docs
touch src/.gitkeep data/.gitkeep assets/.gitkeep docs/.gitkeep

git add .
git commit -m "chore: инициализация структуры проекта"
git push origin main
