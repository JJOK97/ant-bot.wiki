## 프로젝트 설정
1. 레포지토리의 `Projects` 탭에서 `New project` 클릭
2. 템플릿 선택
   - `Board` 선택 (칸반 보드 형식)
   - View 설정: Board, Table 중 선택

## 프로젝트 칼럼 구성
```
[기본 칼럼 구조]
- Backlog: 백로그/제안된 작업
- Todo: 이번 스프린트에 진행할 작업
- In Progress: 진행 중인 작업
- In Review: 리뷰 중인 작업
- Done: 완료된 작업
```

## 자동화 규칙
1. 이슈가 할당되면 자동으로 'Todo'로 이동
2. PR이 생성되면 자동으로 'In Review'로 이동
3. PR이 머지되면 자동으로 'Done'으로 이동
4. PR이 닫히면 연결된 이슈도 자동으로 닫힘
