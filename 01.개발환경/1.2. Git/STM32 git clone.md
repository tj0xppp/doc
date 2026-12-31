1. 첨부된 clone_bash.sh 를 git bash에서 실행
![[../../ZZ. 이미지/{A25B4248-1D25-4B05-9384-6A1AEA209221}.png]]

2. 아래 그림과 같이 STM32폴더에 제품코드, cmsis dsp library, components, common_src, drivers 생성된다.
![[../../ZZ. 이미지/{690A49B5-8F0F-4507-84AC-8F90B04E3803}.png]]

3. submodule로 등록된 코드를 로컬에 저장
```git
git submodule update --init --recursive
```


4. a2550_cms3p 저장소로 이동해 git bash 실행하고 개인 branch 생성 
```git
git branch [branch 이름]
```
![[../../ZZ. 이미지/{E17978AC-827B-450A-AE50-186FAF227CF8}.png]]

5. 생성한 branch로 이동 후 push해 remote 저장소에 등록
```git
git checkout bgmoon
git push origin bgmoon
```
![[../../ZZ. 이미지/{C9C1EBB3-98EC-497A-B290-AB32FC6FFE2C}.png]]
![[../../ZZ. 이미지/{6D1955C1-F59E-452C-BB46-F715D0BEBE66}.png]]

