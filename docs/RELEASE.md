# 发布流程

当前仓库只有两个 GitHub Actions 工作流，发布相关行为以下面的工作流和 `scripts/` 为准。

## 持续集成（ci.yml）

`.github/workflows/ci.yml` 在推送到 `main`、Pull Request 和手动触发时运行：

```bash
gofmt -l .
go test ./...
go vet ./...
go build -trimpath ...
```

## Docker 镜像（docker.yml）

`.github/workflows/docker.yml` 在推送 `v*` tag 或手动触发时运行：

1. `go test ./...`
2. 使用 Buildx 构建并推送 GHCR 镜像。

发布 tag：

```bash
git tag vX.Y.Z
git push origin vX.Y.Z
```

镜像标签：

- `v*` tag：`ghcr.io/<owner>/<repo>:<tag>` 和 `latest`
- 手动运行非 tag ref：只有 `latest`

平台为 `linux/amd64`、`linux/arm64`。`main` 分支推送不会触发该工作流。

工作流不会创建 GitHub Release，也不会编译二进制包。

发布 GHCR 需要 workflow 权限：

```yaml
permissions:
  contents: read
  packages: write
```

工作流使用仓库自带的 `GITHUB_TOKEN` 登录 `ghcr.io`。第一次发布的 package 可能默认为 private；如果要公开拉取，需要在 GitHub Packages 页面把可见性改为 public。

## 二进制发布包

二进制包由 `scripts/build-release.sh` 在本地生成：

```bash
make release-snapshot VERSION=vX.Y.Z
```

`dist/` 下会生成以下目标（每个目标一个 `.tar.gz`）：

- `linux/amd64`
- `linux/arm64`
- `linux/arm/v7`
- `darwin/amd64`
- `darwin/arm64`
- `windows/amd64`
- `windows/arm64`
- `freebsd/amd64`
- `freebsd/arm64`

每个包包含 `opencode2api` 或 `opencode2api.exe`、`README.md`、`config.example.json`、`LICENSE`；`dist/checksums.txt` 包含全部压缩包的 SHA256。

仓库没有自动上传 GitHub Release 的工作流。要让 `scripts/install.sh` / `scripts/install.ps1` 能安装新版本，需要手动把 `dist/*.tar.gz` 和 `dist/checksums.txt` 上传到对应 tag 的 Release，例如：

```bash
gh release create vX.Y.Z dist/*.tar.gz dist/checksums.txt --title vX.Y.Z
```

安装脚本默认读取 GitHub 的 latest Release，它可能落后于仓库最新 tag；必要时用 `--version` 固定到已上传资产的 tag。

## 打 tag

`scripts/release.sh` 负责预检、创建并推送 tag：

```bash
./scripts/release.sh patch        # 下一个补丁版本
./scripts/release.sh minor -n     # 干跑预览
./scripts/release.sh vX.Y.Z
```

脚本会运行 `gofmt -l ./cmd ./internal`、`go vet ./...`、`go test ./...`，然后创建并推送 tag（同时推送当前分支）。推送 tag 后只触发 Docker 镜像工作流；二进制包仍需按上一节生成并上传。

## 本地预检

```bash
make fmt
make test
make vet
make release-snapshot VERSION=vX.Y.Z
```

确认 `dist/` 里有各平台 `.tar.gz` 和 `checksums.txt` 后再推 tag。

## 一键安装脚本检查

仓库提供两个安装脚本，分别覆盖 Unix-like 和 Windows：

- `scripts/install.sh`
- `scripts/install.ps1`

它们依赖 GitHub Release 资产命名：

```text
opencode2api_<version>_<goos>_<goarch>.tar.gz
opencode2api_<version>_<goos>_<goarch>_<variant>.tar.gz
checksums.txt
```

发布新版本前，在本地或目标系统执行 dry-run，确认安装脚本指向的资产名与 `scripts/build-release.sh` 一致：

```bash
OPENCODE2API_VERSION=<new-tag> bash scripts/install.sh --check
```

Windows：

```powershell
.\scripts\install.ps1 -Version <new-tag> -CheckOnly
```

安装说明和 launch 后续命令见 `docs/INSTALL.md`。

## 单目标构建

本地发布和调试共用同一个脚本。要只构建某个目标：

```bash
TARGETS="linux/amd64" CHECKSUMS=false VERSION=vX.Y.Z ./scripts/build-release.sh
```

`TARGETS` 可以放多个以空格分隔的目标，例如：

```bash
TARGETS="linux/amd64 windows/amd64" ./scripts/build-release.sh
```
