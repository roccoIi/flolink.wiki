# 🌱 Welcome to the flolink wiki!

## 1. 소개
Flolink는 가족 간의 소통을 위한 플랫폼으로, 가족구성원들과 일상, 추억을 공유할 수 있습니다.
피드와 반려식물과 기억정원으로 소중한 추억을 함께 공유하고, 가족 일정 관리 캘린더로 일정을 효율적으로 관리합니다. 마이룸을 통해 나만의 개성을 표현하며, 오늘의 감정을 프로필 이미지로 표현하여 감정 상태를 쉽게 공유할 수 있습니다. 이를 통해 가족 간의 유대감을 강화하고, 더 깊이 연결될 수 있는 기회를 제공합니다

## 2. 설계 기록
- [요구사항](https://github.com/roccoIi/flolink/wiki/%EC%84%A4%EA%B3%841.-%EC%B0%A8%EB%B3%84%EC%A0%90-%EB%B0%8F-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD)<br>
- [Database](https://github.com/roccoIi/flolink/wiki/%EC%84%A4%EA%B3%842.-Database)<br>
- [API](https://github.com/roccoIi/flolink/wiki#)

## 3. 역할
<table>
  <tr>
    <th>카테고리</th>
    <th>기능</th>
    <th>설명</th>
  </tr>
  <tr>
    <td rowspan='5' align="center">Backend</td>
    <td rowspan='2' align="center">Login/Logout</td>
    <td>SpringSecurity FilterChain을 이용하여 구현</td>
  </tr>
  <tr>
    <td>OAuth 2.0 | Kakao/Google Social Login Setting</td>
  </tr>
  <tr>
    <td align="center">보안</td>
    <td>JWT를 이용한 AccessToken, RefreshToken 생성 및 관리</td>
  </tr>
  <tr>
    <td align="center">SMS API</td>
    <td>SOLAPI api를 이용한 sms 점유인증 구현</td>
  </tr>
  <tr>
    <td align="center">Calendar</td>
    <td>이용자별 해당 날짜에 등록된 일정 반환 및 등록 (CRUD)</td>
  </tr>
  <tr>
    <td rowspan='3' align="center">TeamLeader</td>
    <td align="center">Cooperation </td>
    <td>Team Notion, GitLab, Jira등 협업 Tool 관리</td>
  </tr>
  <tr>
    <td align="center">Meeting </td>
    <td>Morning Daily Scrum, KPT회고 주도 진행</td>
  </tr>
  <tr>
    <td align="center">Presentation</td>
    <td>프로젝트 발표 및 서비스 소개 영상 제작(촬영/편집)</td>
  </tr>
</table>

## 4. 구현기록
- [SpringSecurity를 이용한 login/logout](https://github.com/roccoIi/flolink/wiki/%EA%B5%AC%ED%98%841.-SpringSecurity)<br>
- [JWT관리](https://github.com/roccoIi/flolink/wiki/%EA%B5%AC%ED%98%842.-JWT) (작성중)<br>
- [SMS 점유인증](https://github.com/roccoIi/flolink/wiki#) (작성중)<br>
- [Calendar](https://github.com/roccoIi/flolink/wiki#) (작성중)