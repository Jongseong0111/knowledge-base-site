# knowledge-base-site

[Quartz v5](https://quartz.jzhao.xyz) 기반 정적 사이트. 콘텐츠는 별도 레포
[`knowledge-base`](https://github.com/Jongseong0111/knowledge-base)를 `content/` **git submodule**로 가져와 빌드한다.

```
knowledge-base (콘텐츠, .md)  ──submodule──▶  content/  ──Quartz build──▶  public/  ──Pages──▶ 웹
```

## 구조

- `content/` — 콘텐츠 레포 submodule (직접 수정하지 말 것. 수정은 knowledge-base 레포에서)
- `home/index.md` — 사이트 홈페이지. 빌드 시 `content/index.md`로 복사됨 (`npm run prep`)
- `quartz.config.yaml` — 사이트 설정 (제목/색/플러그인/그래프 등)
- `.github/workflows/deploy.yml` — push·수동·매일 1회 자동 빌드 & 배포

## 로컬에서 보기

```bash
npm ci
npx quartz plugin install   # 최초 1회 (.quartz/plugins 생성)
npm run site:serve          # http://localhost:8099
```

## 콘텐츠 갱신 반영

`knowledge-base` 레포에 push한 뒤:

```bash
git submodule update --remote --merge content   # 최신 콘텐츠 당기기
git commit -am "chore: bump content"             # submodule 포인터 갱신
git push                                          # → Actions가 빌드/배포
```

> 매일 cron(KST 03:00)으로도 자동 최신화된다. 즉시 반영하려면 위처럼 push 하거나
> GitHub Actions 탭에서 워크플로를 수동 실행(workflow_dispatch).

## Quartz 업그레이드

```bash
git fetch upstream && git merge upstream/v5
```
