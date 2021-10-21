
## git 여러가지 정리  
### .gitconfig 파일 위치  
- C:\Users\<사용자>\.gitconfig
  
### git add 취소 
- git reset HEAD // 모든 add 파일을 원상태 복구 
- git reset HEAD add1.txt // add1.txt 파일만 복구 
- git restore --staged * // 모든 add 파일 복구
- git restore --staged add1.txt // add1.txt 파일만 복구  
[reference](https://blog.naver.com/nabiro/222204728193)  

### git reset vs restore  
- TODO

### git stash 
- git stash : 내가 수정한 소스를 스택 한켠에 옮겨두어 저장하고 이전 commit 시점으로 돌아간다  
- git pull : 다시 git 에서 소스를 내려받는다, 나의 로컬을 최신 상태로 만듬  
- git stash pop : 최신상태에서 스택 한켠에 옮겨두었던 소스를 그 위에 쌓는다, 상태를 HEAD로 변경  
[reference](https://goddaehee.tistory.com/253)

### git 덮어쓰기 
- git fetch --all 
- git reset --hard [origin/master, origin/branch_name]  
[reference](https://taewooblog.tistory.com/150)


