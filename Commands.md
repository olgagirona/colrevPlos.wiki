Crear el environment \\
 python -m venv venv-colrev

Activarlo \\
 source venv-colrev/bin/activate

Crear repositorio colrev  \\
colrev init

Abrirlo en visual studio code \\
code . &

Push el repositorio a git \\
git remote add origin https://github.com/olgagirona/ColRevPlos.git
 git branch -M main
 git push -u origin main

Desactivar environment \\
deactivate