# 📊 OpenObserve Service

A modular Docker Compose configuration system for OpenObserve observability platform with support for multiple environments and simplified configuration.

## 🚀 Quick Start

### 1. Build Configurations

Generate all deployment configurations using stackbuilder:

```bash
sb build
```

This creates ready-to-use Docker Compose configurations in the `build/` directory from source components in `components/`.

### 2. Choose Your Configuration

Navigate to your desired configuration:

```bash
# Development with port forwarding
cd build/forwarding/

# DevContainer environment  
cd build/devcontainer/

# Production with Let's Encrypt SSL
cd build/letsencrypt/

# Production with Step CA SSL
cd build/step-ca/base/
```

### 3. Configure Environment

Copy and customize the environment file:

```bash
cp .env.example .env
# Edit .env with your values
```

### 4. Deploy

Start the services:

```bash
docker compose up --build -d
```

Access: `http://localhost:5080` (for forwarding mode)

## 📁 Directory Structure

- **`build/`** - Final Docker Compose configurations ready for deployment
- **`components/`** - Source components that are combined by stackbuilder to create final configurations

## 🔧 Available Configurations

### Environments

- **devcontainer**: Development environment with workspace network
- **forwarding**: Development environment with port forwarding (5080:5080)
- **letsencrypt**: Production with Let's Encrypt SSL certificates
- **step-ca**: Production with Step CA SSL certificates

### Extensions

- **step-ca-trust**: Adds Step CA trust configuration for secure certificate handling

## 🔧 Environment Variables

### Base Configuration

- `COMPOSE_PROJECT_NAME`: Project name for Docker Compose (default: openobserve)
- `ZO_ROOT_USER_EMAIL`: Root user email for OpenObserve
- `ZO_ROOT_USER_PASSWORD`: Root user password for OpenObserve

### Let's Encrypt Configuration

- `VIRTUAL_PORT`: Port for nginx-proxy (default: 5080)
- `VIRTUAL_HOST`: Domain for nginx-proxy
- `LETSENCRYPT_HOST`: Domain for SSL certificate
- `LETSENCRYPT_EMAIL`: Email for certificate registration

### Step CA Configuration

- `VIRTUAL_PORT`: Port for nginx-proxy (default: 5080)
- `VIRTUAL_HOST`: Domain for nginx-proxy
- `LETSENCRYPT_HOST`: Domain for SSL certificate
- `LETSENCRYPT_EMAIL`: Email for certificate registration

### Step CA Trust Extension

- `STEP_CA_TRUST`: Enable Step CA trust (default: true)
- `STEP_CA_TRUST_RESTART`: Restart on trust changes (default: true)

## 🐳 Docker Images

OpenObserve provides two Docker images:

- **OSS (Open Source)**: `public.ecr.aws/zinclabs/openobserve:latest` - Free and open source version
- **Enterprise**: `public.ecr.aws/zinclabs/openobserve-enterprise:latest` - Enterprise version with additional features

By default, this configuration uses the OSS image. To use the Enterprise image, modify the `image` field in [`components/base/docker-compose.yml`](components/base/docker-compose.yml).

## 🔐 Authentication

OpenObserve uses built-in authentication with configurable root user credentials.

## 🛠️ Development

### Adding New Configurations

1. Add new environment or extension components in `components/`
2. Update [`stackbuilder.toml`](stackbuilder.toml) configuration
3. Run `sb build` to regenerate all configurations

### Modifying Existing Components

1. Edit source files in `components/`
2. Run `sb build` to regenerate configurations
3. The `build/` directory will be completely recreated

## 🆘 Troubleshooting

**Build Issues:**

- Ensure stackbuilder is installed: <https://github.com/zyrakq/stackbuilder>
- Check component file syntax
- Verify all required files exist

**OpenObserve Issues:**

- Check environment variables configuration
- Verify data volume permissions
- Review container logs: `docker logs openobserve`
- Check network connectivity

**SSL Issues:**

- **Let's Encrypt**: Verify domain DNS and letsencrypt-manager
- **Step CA**: Check step-ca-manager and virtual network config

## 📝 Notes

- The `build/` directory is automatically generated and should not be edited manually
- Environment variables in generated files use `$VARIABLE_NAME` format for proper interpolation
- Each generated configuration includes a complete `docker-compose.yml` and `.env.example`
- OpenObserve data is persisted in named Docker volumes
