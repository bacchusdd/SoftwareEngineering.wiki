1. 메인 local과 origin 동기화 git checkout main && git pull origin main
2. git checkout [branch_name]작업중인 브랜치로 이동

브랜치에서 개발...

1. 개발 브랜치에서 메인 브랜치에 rebase하기 git checkout [branch_name] && git rebase main
2. 충돌 파일 적절히 변경 후 저장 git add .
3. rebase 진행 git rebase --continue
4. main에서 개발 브랜치 병합 git checkout main && git merge [branch_name]
5. remote도 변경 git push origin main
