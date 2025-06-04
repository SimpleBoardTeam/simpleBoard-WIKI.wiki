# 프로젝트 위키

&gt; 이 문서는 [프로젝트 이름]의 구조, 가이드, 정책 등을 정리한 문서입니다.

---

## 📂 목차

- [1. 프로젝트 소개](#1-프로젝트-소개)
- [2. 개발 환경 세팅](#2-개발-환경-세팅)
- [3. 브랜치 전략](#3-브랜치-전략)
- [4. 커밋 컨벤션](#4-커밋-컨벤션)
- [5. 코드 스타일 가이드](#5-코드-스타일-가이드)
- [6. 배포 프로세스](#6-배포-프로세스)
- [7. 자주 묻는 질문 (FAQ)](#7-자주-묻는-질문-faq)

---

## 1. 프로젝트 소개

- 목적:
- 주요 기능:
- 기술 스택:
  - 백엔드: 
  - 프론트엔드: 
  - 인프라: 

---

## 2. 개발 환경 세팅

### 요구 사항

- Java 17 이상
- Node.js 18+
- Docker

### 세팅 절차

```bash
git clone https://github.com/your-org/project.git
cd project
./gradlew build
```
</code></pre>
<hr>
<h2>3. 브랜치 전략</h2>

브랜치 이름 | 설명
-- | --
main | 운영 브랜치
dev | 개발 통합 브랜치
feat/* | 기능 개발 브랜치
fix/* | 버그 수정 브랜치


<hr>
<h2>4. 커밋 컨벤션</h2>
<pre><code class="language-bash">&lt;type&gt;(&lt;scope&gt;): &lt;subject&gt;
</code></pre>
<p>예시:</p>
<pre><code class="language-bash">feat(login): 소셜 로그인 기능 추가
fix(api): 응답 예외 처리 수정
</code></pre>
<ul>
<li>
<p>feat: 기능 추가</p>
</li>
<li>
<p>fix: 버그 수정</p>
</li>
<li>
<p>docs: 문서 변경</p>
</li>
<li>
<p>style: 스타일 변경</p>
</li>
<li>
<p>refactor: 리팩토링</p>
</li>
</ul>
<hr>
<h2>5. 코드 스타일 가이드</h2>
<ul>
<li>
<p>백엔드: Google Java Style</p>
</li>
<li>
<p>프론트엔드: Prettier + ESLint</p>
</li>
<li>
<p>코드 리뷰 시 스타일 일관성 유지</p>
</li>
</ul>
<hr>
<h2>6. 배포 프로세스</h2>
<ol>
<li>
<p>PR → <code inline="">dev</code> 브랜치</p>
</li>
<li>
<p><code inline="">dev</code> → <code inline="">main</code> merge 시 운영 배포</p>
</li>
<li>
<p>CI/CD: GitHub Actions 사용</p>
</li>
</ol>
<hr>
<h2>7. 자주 묻는 질문 (FAQ)</h2>
<p><strong>Q. 환경 변수는 어디에 설정하나요?</strong><br>
→ <code inline="">.env.dev</code>, <code inline="">.env.prod</code> 파일에 설정합니다.</p>
<p><strong>Q. 로그 파일 위치는 어디인가요?</strong><br>
→ <code inline="">/home/ec2-user/backend.log</code></p>