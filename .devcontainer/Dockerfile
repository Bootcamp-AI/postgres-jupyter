# Start from a common Python base image
FROM python:3.11-slim

# Set working directory inside the container
WORKDIR /workspaces/codespace-postgres

# Install necessary system dependencies for psycopg2 (PostgreSQL adapter)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    libpq-dev \
    gcc && \
    rm -rf /var/lib/apt/lists/*

# Install Python packages
RUN pip install --no-cache-dir \
    jupyterlab \
    pandas \
    sqlalchemy \
    psycopg2-binary \
    ipython-sql # Allows using %%sql magic in notebooks

# Default command to run Jupyter Lab
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root"]