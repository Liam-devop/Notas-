# Mi Sitio Flask + Vercel

Proyecto base con Flask listo para subir a GitHub y desplegar en Vercel.

## Requisitos
- Python 3.10+
- Git

## Ejecutar localmente

```bash
python -m venv venv
```

### Windows
```bash
venv\Scripts\activate
```

### macOS / Linux
```bash
source venv/bin/activate
```

```bash
pip install -r requirements.txt
python app.py
```

Abrirá en:
`http://127.0.0.1:5000`

## Subir a GitHub

```bash
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

## Desplegar en Vercel

1. Crea una cuenta o entra a Vercel.
2. Importa tu repositorio de GitHub.
3. Haz deploy.
4. Luego agrega tu dominio en `Settings > Domains`.

## DNS en Namecheap

Vercel normalmente te pedirá registros como estos:

- Tipo: `A`
  - Host: `@`
  - Valor: `76.76.21.21`

- Tipo: `CNAME`
  - Host: `www`
  - Valor: `cname.vercel-dns.com`

Revisa siempre los valores exactos que te muestre Vercel al conectar el dominio.
