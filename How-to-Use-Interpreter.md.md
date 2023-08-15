## 명령줄 구문
```powershell
npm start index.ts [script_file]
```
- `script_file`을 지정하지 않으면 자동으로 REPL이 동작합니다.
  - Redirection을 사용하여 입력이 가능합니다. 단, 이 경우 프롬프트 문자(`> `)가 표시됩니다.
    - e.g. `npx ts-node index.ts < script_file`
    - e.g. `type script_file > npx ts-node index.ts`
- `script_file`을 지정하면 해당 파일로부터 스크립트를 읽어들여 실행합니다. 이 때에는 프롬프트 문자(`> `)가 표시되지 않습니다.
- 디버깅을 하고자 하는 경우 `npm start` 대신 `npx ts-node`를 이용합니다.

## REPL
- 한 줄마다 스크립트를 실행합니다.
  - 사용자가 입력하는 경우, 매 enter마다 스크립트를 실행합니다.
- `Ctrl+D`를 누르면 REPL을 종료합니다.