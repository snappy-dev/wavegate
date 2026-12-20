# 지금 올릴 최소 세트

이 폴더에는 README.md 와 CITATION.cff 두 개만 있습니다. 논문에 이미 공개된
내용뿐이라 과제 공개 승인과 무관하게 올릴 수 있고, 포스터 QR이 죽지 않게 하는 것이
목적입니다.

## 올리기

```powershell
cd F:\project_UAD\release\_upload_now
git init
git add .
git commit -m "WaveGate (WACV 2027): project page"
git branch -M main
git remote add origin https://github.com/snappy-dev/wavegate.git
git push -u origin main
```

git 설치가 없거나 번거로우면, 저장소 첫 화면의 "creating a new file" 링크로
README.md 내용을 붙여넣어도 결과는 같습니다.

## 승인 후 전체 공개

승인이 나면 이 폴더가 아니라 `..\wavegate\` (28 MB) 를 올립니다. 같은 저장소에
덮어쓰면 됩니다.

```powershell
cd F:\project_UAD\release\wavegate
git init
git add .
git commit -m "WaveGate (WACV 2027): code, configs, manifests, results"
git branch -M main
git remote add origin https://github.com/snappy-dev/wavegate.git
git push -u origin main --force
```

그 전에 할 일:
- README.md 의 `TODO — add the Zenodo DOI` 를 실제 DOI 로 교체
- 체크포인트와 predictions_*.csv 를 Zenodo 레코드로 업로드
