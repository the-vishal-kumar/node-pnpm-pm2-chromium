# 🔄 Updating the Docker Image Repository

This repository contains the Docker configuration for the `thevishalkumar/node-pnpm-pm2-chromium` image.

If you make changes to the `Dockerfile`, update dependencies, or modify supporting files, follow the steps below to ensure the new image is built, tagged, and pushed properly.

---

## 🛠 What You Can Modify

- Update Node.js version (e.g., `node:26-alpine`)
- Change or upgrade base dependencies (e.g., Chromium, pnpm, pm2)
- Modify environment variables or install flags
- Add support scripts (e.g., test, healthcheck)
- Improve or extend `README.md`

---

## 🔧 Steps to Update & Push Manually

1. **Make your changes**
    ```bash
    git pull
    # edit Dockerfile or other files
    ```

2. **Build the updated image**
    ```bash
    docker build -t node-pnpm-pm2-chromium .
    ```

3. **Tag the image**
    ```bash
    docker tag node-pnpm-pm2-chromium thevishalkumar/node-pnpm-pm2-chromium:latest
    docker tag node-pnpm-pm2-chromium thevishalkumar/node-pnpm-pm2-chromium:26
    docker tag node-pnpm-pm2-chromium thevishalkumar/node-pnpm-pm2-chromium:26-chromium
    ```

4. **Push the tags** (after `docker login`)
    > These commands push a single platform and replace the multi-arch tag. To keep both platforms, use the `docker buildx build` command in the [README](./README.md#%EF%B8%8F-build-the-image-multi-platform).

    ```bash
    docker push thevishalkumar/node-pnpm-pm2-chromium:latest
    docker push thevishalkumar/node-pnpm-pm2-chromium:26
    docker push thevishalkumar/node-pnpm-pm2-chromium:26-chromium
    ```

---

## ⚙️ CI/CD Auto Publish (GitHub Actions)

The [publish workflow](./.github/workflows/docker-publish.yml) does this:

- Make sure your changes are committed to the default branch.
- GitHub Actions will:
  - Build the updated image
  - Tag it (based on your config)
  - Push to Docker Hub

📝 You can check build status under the [Actions](../../actions) tab.

---

## 💡 Tagging Conventions

| Tag | Meaning |
|-----|---------|
| `latest` | Newest build |
| `26`, `26-chromium` | Newest build of the Node.js major |
| `vX.Y.Z` | (Optional) Published when a `v*` git tag is pushed |

See [Available Tags](./README.md#%EF%B8%8F-available-tags) for the full list.

---

## ✅ Best Practices

- Test the image locally with `docker run` before pushing
- Keep `README.md` and `Dockerfile` in sync
- Use multi-stage builds if size becomes a concern
- Use `.dockerignore` to skip unnecessary files during build
- Use semantic commits or PRs for traceability

---

## 🙋 Need Help?

Reach out to **Vishal Kumar**  
📧 [vishal194kumar@gmail.com](mailto:vishal194kumar@gmail.com)  
Or open an issue in the repo.
