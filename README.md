# LectoraIA 📖

Sistema inteligente de análisis del proceso lector.
**Unidad Educativa Mariscal Antonio José de Sucre — Cochabamba, Bolivia**

---

## Instalación local

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU-USUARIO/lectoraIA.git
cd lectoraIA

# 2. Crear entorno virtual
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Correr la app
python app.py
# → Abre http://localhost:5000
```

---

## Usuarios de prueba

| Email | Contraseña | Rol |
|---|---|---|
| admin@lectoraia.edu.bo | admin123 | Administrador |
| camila@lectoraia.edu.bo | docente123 | Docente |

---

## Estrategia de ramas Git

```
main        → producción estable (solo recibe merges desde develop)
develop     → integración continua (rama de trabajo principal)
feature/*   → funcionalidades nuevas (se crean desde develop)
hotfix/*    → correcciones urgentes en producción (se crean desde main)
```

### Flujo de trabajo paso a paso

```bash
# ── Configuración inicial (una sola vez) ─────────────────────────────────

git init
git remote add origin https://github.com/TU-USUARIO/lectoraIA.git
git add .
git commit -m "chore: estructura inicial del proyecto"
git push -u origin main

# Crear rama develop
git checkout -b develop
git push -u origin develop


# ── Para cada nueva funcionalidad ────────────────────────────────────────

# 1. Estar en develop y actualizarla
git checkout develop
git pull origin develop

# 2. Crear la rama feature
git checkout -b feature/login
# (trabaja en tu código...)

# 3. Hacer commits descriptivos
git add .
git commit -m "feat: formulario de login con validación"
git commit -m "feat: autenticación por rol (admin, docente, estudiante)"

# 4. Subir la rama
git push -u origin feature/login

# 5. Hacer Pull Request en GitHub: feature/login → develop
#    (se revisa, se aprueba, se hace merge en GitHub)

# 6. Actualizar develop localmente
git checkout develop
git pull origin develop

# 7. Eliminar la rama feature ya mergeada
git branch -d feature/login
git push origin --delete feature/login


# ── Cuando develop está listo para producción ────────────────────────────

git checkout main
git merge develop
git tag -a v0.1.0 -m "Login y dashboard básico"
git push origin main --tags
```

### Convención de nombres de commits

```
feat:    nueva funcionalidad
fix:     corrección de bug
chore:   configuración, dependencias
style:   cambios de CSS/UI (sin lógica)
refactor: refactorización de código
docs:    cambios en documentación
```

### Ramas planificadas del proyecto

| Rama | Funcionalidad |
|---|---|
| `feature/login` | Autenticación y roles |
| `feature/dashboard` | Panel principal del docente |
| `feature/sesion-lectura` | Registro de sesión con micrófono |
| `feature/reportes` | Reportes individuales y grupales |
| `feature/gestion-estudiantes` | CRUD de estudiantes |
| `feature/speech-recognition` | Integración de reconocimiento de voz |

