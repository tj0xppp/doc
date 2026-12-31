표준 Glob 패턴은 파일 경로 매칭을 위해 널리 사용되는 간단한 규칙을 제공한다. 아래에 주요 Glob 패턴과 그 예시를 포함해 설명

1. **`*` (와일드카드)**
    
    - 0개 이상의 문자를 매칭
    - 예시: `*.txt`
        - 설명: 현재 디렉토리에 있는 모든 `.txt` 파일을 매칭
        - 매칭 예: `file.txt`, `document.txt`, `notes.txt`
        - 매칭되지 않는 예: `file.doc`, `readme.md`
          
2. **`?` (문자 와일드카드)**
    
    - 한 개의 문자를 매칭
    - 예시: `file?.txt`
        - 설명: `file` 다음에 한 글자가 오고, 그 뒤에 `.txt`가 오는 파일을 매칭
        - 매칭 예: `file1.txt`, `fileA.txt`, `fileB.txt`
        - 매칭되지 않는 예: `file.txt` (문자가 없음), `file12.txt` (문자가 2개)
          
3. **`[...]` (문자 클래스)**
    
    - 대괄호 안에 포함된 문자 중 하나를 매칭
    - 예시: `[abc]*.txt`
        - 설명: 파일 이름이 'a', 'b', 'c' 중 하나로 시작하고, 그 뒤에 어떤 문자든 올 수 있으며, `.txt`로 끝나는 파일을 매칭
        - 매칭 예: `a_file.txt`, `bfile.txt`, `c123.txt`
        - 매칭되지 않는 예: `dfile.txt`, `afile.doc`
          
4. **`[!...]` (부정 문자 클래스)**
    
    - 대괄호 안에 포함된 문자를 제외한 문자 중 하나를 매칭
    - 예시: `*[!0-9].txt`
        - 설명: 파일 이름이 숫자로 끝나지 않는 모든 `.txt` 파일을 매칭
        - 매칭 예: `fileA.txt`, `document.txt`, `notes!.txt`
        - 매칭되지 않는 예: `file0.txt`, `report3.txt`
          
5. **`**` (재귀적인 매칭)**
    
    - 모든 디렉토리를 재귀적으로 매칭
    - 예시: `**/*.txt`
        - 설명: 현재 디렉토리와 하위 디렉토리에 있는 모든 `.txt` 파일을 매칭
        - 매칭 예: `file.txt`, `docs/document.txt`, `subdir/notes.txt`
        - 매칭되지 않는 예: `file.doc`, `docs/image.jpg`


다양한 Glob 패턴 예시 

1. **`*.bak`**
   - 설명: 확장자가 `.bak`인 모든 백업 파일을 무시
   - 예시: `file.bak`, `backup.bak`

2. **`!important.txt`**
   - 설명: `important.txt` 파일은 무시하지 않는다(반드시 추적한다). 주의: `.gitignore` 파일에서 제외를 의미하는 `!`는 해당 경로가 이전에 무시된 상태여야 한다.
   - 예시: `important.txt`

3. **`*.tmp`**
   - 설명: 확장자가 `.tmp`인 모든 임시 파일을 무시한다.
   - 예시: `tempfile.tmp`, `123.tmp`

4. **`logs/**`**
   - 설명: `logs` 디렉토리와 그 안의 모든 파일과 디렉토리를 무시한다.
   - 예시: `logs/app.log`, `logs/2023/debug.log`

5. **`debug/*`**
   - 설명: `debug` 디렉토리 바로 아래의 모든 파일과 디렉토리를 무시한다. `.gitignore`에서는 무시된 디렉토리의 내용도 함께 무시되므로 결과적으로 `debug` 아래 전체가 무시된다.
   - 예시: `debug/file.txt`, `debug/error.log`

6. **`*.class`**
   - 설명: 확장자가 `.class`인 모든 컴파일된 Java 파일을 무시한다.
   - 예시: `Main.class`, `App.class`

7. **`target/`**
   - 설명: `target` 디렉토리와 그 안의 모든 파일과 서브 디렉토리를 무시한다. 주로 Maven 빌드 아티팩트다.
   - 예시: `target/output.jar`, `target/test-classes/`

8. **`*.swp`**
   - 설명: Vim 에디터에서 생성하는 스왑 파일을 무시한다.
   - 예시: `file.txt.swp`, `.gitignore.swp`

9. **`*.log.*`**
   - 설명: 확장자가 `.log.`로 시작하는 모든 파일을 무시한다. 예를 들어, 로그 파일에 숫자나 날짜가 추가된 경우에 유용하다
   - 예시: `app.log.1`, `error.log.20230601`

10. **`venv/`**
    - 설명: Python 가상환경 디렉토리인 `venv`를 무시한다.
    - 예시: `venv/bin/python`, `venv/lib/site-packages`

이 예시들은 다양한 상황에서 유용하게 사용할 수 있는 `.gitignore` 패턴들이다. 이러한 패턴들을 활용하면 프로젝트에서 추적할 필요가 없는 파일과 디렉토리를 효율적으로 무시할 수 있다.