<div align="center">

# ARA · 아티스트 릴스 옥션

**작가의 제작 숏폼으로 작품을 발견하고, 원화를 실시간 경매로 사고, 디지털 보증서로 소유 이력을 남기는 미술품 경매 플랫폼**

보고, 입찰하고, 소장하는 곳

</div>



## 📌 목차

- [📚 서비스 소개](#-서비스-소개)
- [💡 기획 배경](#-기획-배경)
- [📋 프로젝트 개요](#-프로젝트-개요)
- [👥 팀원 소개](#-팀원-소개)
- [✨ 주요 기능](#-주요-기능)
  - [🎬 숏폼 피드](#-숏폼-피드)
  - [🏠 홈](#-홈)
  - [🔍 경매 둘러보기](#-경매-둘러보기)
  - [🖼 작품 · 경매 상세](#-작품--경매-상세)
  - [⚡ 실시간 입찰](#-실시간-입찰)
  - [🔔 실시간 알림](#-실시간-알림)
  - [📋 입찰 · 낙찰 내역과 관심 경매](#-입찰--낙찰-내역과-관심-경매)
  - [💳 낙찰 결제와 배송](#-낙찰-결제와-배송)
  - [💰 ARA 포인트와 입찰 보증금](#-ara-포인트와-입찰-보증금)
  - [🎨 작품 출품 4단계](#-작품-출품-4단계)
  - [🖌 작가 스튜디오](#-작가-스튜디오)
  - [📜 디지털 보증서 진위 조회](#-디지털-보증서-진위-조회)
  - [🗂 소장 작품과 재판매](#-소장-작품과-재판매)
  - [🔎 검색 · 작가 페이지](#-검색--작가-페이지)
  - [🛡 운영 콘솔](#-운영-콘솔)
  - [📱 모바일 웹](#-모바일-웹)
- [🛠 기술 스택](#-기술-스택)
- [🏗 시스템 아키텍처](#-시스템-아키텍처)
- [🗄 데이터 설계](#-데이터-설계)
- [📡 API · 이벤트 명세](#-api--이벤트-명세)
- [🔬 핵심 기술 상세](#-핵심-기술-상세)
- [🙋 담당한 역할](#-담당한-역할)
- [🔬 문제 해결과 핵심 기술](#-문제-해결과-핵심-기술)
- [📝 회고](#-회고)

## 📚 서비스 소개

ARA는 신진 작가가 작업 과정을 담은 숏폼을 올리고, 컬렉터가 숏폼 피드와 AI 추천으로 취향에 맞는 작품을 찾아 **원화를 실시간 경매로 구매**하는 서비스입니다.

입찰할 때는 입찰 금액의 30%를 ARA 포인트 보증금으로 묶어 낙찰 후 미결제를 막습니다. 낙찰된 작품은 판매자가 ARA로 보내고, ARA가 실물을 검수한 뒤 구매자에게 보냅니다. 구매를 확정하면 **블록체인(Polygon Amoy 테스트넷) 디지털 보증서**가 구매자에게 이전되고, 누구나 보증서 번호로 작품의 등록 정보와 소유 이력을 조회할 수 있습니다.

```text
[1 제작·등록]          [2 발견·경매]           [3 결제·배송]            [4 확정·이전]          [5 소장·재판매]
숏폼·작품 출품    →    숏폼·추천 피드     →    낙찰 결제            →   구매 확정         →   소장 작품 확인
AI 유사도 검사         보증금 입찰·마감 연장    판매자 → ARA 입고          보증서 이전            재판매 등록
운영자 검수            실시간 전파              실물 검수·보증서 발행
```

## 💡 기획 배경

2030 컬렉터는 1,000만 원 이하 작품을 주로 사고, SNS로 작가를 발견하고 소통한다는 분석이 있습니다. 신진 작가도 인스타그램 릴스로 작업 과정을 공개하며 관심을 모읍니다.

하지만 판매는 대부분 **DM 직거래**로 흩어집니다. 대금 보호도, 가격 경쟁도, 배송·분쟁 처리도 없습니다. 릴스로 들어온 사람은 그 작품 하나만 보고 떠나고, 온라인으로 산 원화의 진위와 이력을 확인할 방법도 약합니다.

영상으로 상품을 보여 주고 시간 제한 경쟁 입찰로 파는 방식의 수요는 해외 라이브 경매 플랫폼(Whatnot, 2025년 거래액 약 80억 달러)이 보여 줬습니다. ARA는 이 방식을 미술 원화에 적용해 **숏폼 발견 → 경매 → 안전한 결제 → 소유 이력**을 하나의 흐름으로 묶었습니다.

| 문제 | ARA의 해결 |
| --- | --- |
| DM 직거래에는 대금 보호·가격 경쟁·배송 처리가 없음 | 숏폼에서 경매로 바로 잇고, 보증금 입찰과 에스크로 결제, ARA 실물 검수 후 발송 |
| 릴스로 들어온 사람이 다른 작가를 발견할 경로가 없음 | 시청·좋아요 행동과 작품 이미지 특징으로 만든 개인 추천 피드 |
| 남의 작품을 도용해 올려도 걸러내기 어려움 | AI 이미지 유사도 검사와 운영자 사진·영상 검수 |
| 온라인 원화의 진위·이력 확인 수단이 약함 | 공개 조회 가능한 블록체인 디지털 보증서와 소유 이력 |

> 원안의 암호화폐 정산, 블록체인 경매, 재판매 로열티 자동 입금은 법·기술 검토 후 원화 PG 결제, 자체 서버 실시간 경매, 1차 범위 제외로 바꿨습니다.

## 📋 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | ARA (Artist Reels Auction, 아티스트 릴스 옥션) |
| 프로젝트 유형 | 숏폼 기반 미술품 실시간 경매 플랫폼 |
| 개발 기간 | 2026.10.13 ~ 종료일 확인 필요 |
| 개발 인원 | 6명 |
| 플랫폼 | Web Application (데스크톱 · 모바일 웹) |
| 아키텍처 | 도메인별 마이크로서비스 6개 + 워커 2개, 모노레포 |
| 배포 환경 | AWS ECS Fargate · CloudFront · RDS · ElastiCache · SNS/SQS · Terraform · Jenkins |

## 👥 팀원 소개



<table>
  <tr>
    <td align="center" width="33%">
      <b>양금규</b><br/>BE · FE · 작품·숏폼<br/><!-- @아이디 --><br/><br/>
      작품 출품·검수 API, 숏폼 피드<br/>
      미디어 워커(FFmpeg HLS)·댓글·알림함
    </td>
    <td align="center" width="33%">
      <b>조성진</b><br/>BE · FE · 경매<br/><a href="https://github.com/jinkong9">@jinkong9</a><br/><br/>
      실시간 경매 엔진(입찰·보증금·마감)<br/>
      WebSocket 실시간 전파·마감 몰림 부하 검증
    </td>
    <td align="center" width="33%">
      <b>명현철</b><br/>BE · FE · 거래·결제<br/><!-- @아이디 --><br/><br/>
      토스페이먼츠 결제·포인트 지갑·복식부기 원장<br/>
      입찰 보증금 API·정산, 전체 화면 목업
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <b>황경석</b><br/>BE · FE · 회원·보증서<br/><!-- @아이디 --><br/><br/>
      JWT 인증(RS256·JWKS)·회원가입<br/>
      ERC-721 보증서 컨트랙트·체인 워커
    </td>
    <td align="center" width="33%">
      <b>손수호</b><br/>AI<br/><!-- @아이디 --><br/><br/>
      CLIP 이미지 유사도 검사<br/>
      개인 추천 피드·취향 온보딩
    </td>
    <td align="center" width="33%">
      <b>오수만</b><br/>INFRA<br/><!-- @아이디 --><br/><br/>
      AWS ECS Fargate·Terraform 구축<br/>
      Jenkins CI/CD·모니터링
    </td>
  </tr>
</table>

## ✨ 주요 기능

> 화면의 작품 사진은 시안용 이미지입니다.

### 🎬 숏폼 피드

> 작가의 제작 과정 숏폼을 위아래로 넘기며 봅니다. 영상 옆 경매 카드에서 현재가와 남은 시간을 실시간으로 확인하고 바로 입찰할 수 있습니다. 좋아요·댓글·저장·공유를 할 수 있고, 추천·팔로우·최신 탭으로 피드를 바꿉니다.

<table>
  <tr>
    <th>숏폼 피드 화면</th>
    <th>숏폼 넘기기 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/02-shortform-feed.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/02-shortform-feed.gif" width="396" /></td>
  </tr>
</table>

### 🏠 홈

> 오늘의 숏폼과 그 작품의 경매를 크게 보여 주고, 곧 마감되는 경매·숏폼 큐레이션·작가 조명을 이어서 보여 줍니다. 마감 시각이 지나면 카드가 그 자리에서 낙찰·유찰 결과로 바뀝니다.

<table>
  <tr>
    <th>홈 화면</th>
    <th>홈 둘러보기 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/01-home-hero.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/01-home.gif" width="396" /></td>
  </tr>
</table>

### 🔍 경매 둘러보기

> 진행 중 · 오픈 예정 · 경매 결과 탭에서 재료 · 현재가 · 작가 필터와 정렬로 경매를 찾습니다. 경매 결과 탭은 낙찰가와 결제 완료 여부를 공시합니다. 로그인하지 않아도 둘러볼 수 있습니다.

<table>
  <tr>
    <th>경매 둘러보기 화면</th>
    <th>필터 · 결과 탭 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/03-auctions-live.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/03-auctions.gif" width="396" /></td>
  </tr>
</table>

### 🖼 작품 · 경매 상세

> 숏폼과 작품 사진 갤러리 옆에 현재가 · 남은 시간 · 다음 최소 입찰가를 보여 줍니다. 아래 탭에서 작품 정보 · 입찰 내역 · 소유 이력 · 보증서를 보고, `실제 크기로 벽에 걸어 보기`로 실측 비율의 작품을 빈 벽에 걸어 봅니다.

<table>
  <tr>
    <th>작품 · 경매 상세 화면</th>
    <th>상세 탭 · 벽에 걸어 보기 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/04-auction-detail.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/04-auction-detail.gif" width="396" /></td>
  </tr>
</table>

### ⚡ 실시간 입찰

> 입찰하면 입찰 금액의 30%가 ARA 포인트 보증금으로 묶이고, 다른 사람에게 밀리면 바로 돌려받습니다. 마감 2분 안에 입찰이 들어오면 2분이 남도록 마감이 늘어나고(원래 마감에서 최대 10분), 현재가 · 입찰 수 · 마감 시각은 보고 있는 모든 화면에 실시간으로 반영됩니다. 마감되면 서버가 낙찰 · 유찰을 한 번만 확정합니다.

<table>
  <tr>
    <th>입찰 시트 화면</th>
    <th>입찰 흐름 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/05-bid-sheet.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/05-bid.gif" width="396" /></td>
  </tr>
</table>

### 🔔 실시간 알림

> 낙찰되면 화면에 바로 토스트가 뜨고, 다른 사람에게 밀린 상회 알림은 여러 건을 하나로 묶어 잠깐 보여 줍니다. 낙찰 · 상회 · 결제 완료 · 발송 · 구매 확정 알림은 알림함에 쌓입니다.

<table>
  <tr>
    <th>알림 패널 화면</th>
    <th>실시간 알림 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/05-notification-panel.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/05-notifications.gif" width="396" /></td>
  </tr>
</table>

### 📋 입찰 · 낙찰 내역과 관심 경매

> 진행 중 · 낙찰 · 종료 탭에서 내 입찰이 최고가인지, 밀렸는지, 결제를 기다리는지 한눈에 보고 `다시 입찰` · `결제하기`로 이어 갑니다. 마음에 드는 경매는 관심 경매로 저장합니다.

<table>
  <tr>
    <th>입찰 · 낙찰 내역 화면</th>
    <th>내역 탭 · 관심 경매 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/06-my-bids.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/06-my-bids.gif" width="396" /></td>
  </tr>
</table>

### 💳 낙찰 결제와 배송

> 낙찰자는 24시간 안에 남은 금액(낙찰가의 70% + 구매 수수료 + 배송비)을 포인트 · 토스페이먼츠 결제창(카드 · 간편결제) · 가상계좌로 결제합니다. 결제 후에는 판매자 발송 → ARA 입고 · 실물 검수 → 구매자 발송 단계를 주문 화면에서 확인하고 구매를 확정합니다. 실물이 다르면 거래를 취소하고 전액 환불합니다.

<table>
  <tr>
    <th>낙찰 결제 화면</th>
    <th>결제 흐름 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/07-checkout.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/07-checkout.gif" width="396" /></td>
  </tr>
</table>

### 💰 ARA 포인트와 입찰 보증금

> 카드 · 가상계좌로 포인트를 충전하고 내역을 보고 출금을 신청합니다. 입찰 보증금으로 묶인 금액과 그 경매 목록을 따로 보여 줍니다.

<table>
  <tr>
    <th>ARA 포인트 화면</th>
    <th>포인트 충전 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/07-wallet.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/07-wallet.gif" width="396" /></td>
  </tr>
</table>

### 🎨 작품 출품 4단계

> 숏폼 영상 → 작품 정보(실측 크기 · 재료) → 경매 조건(시작가 · 24/48시간 · 즉시 또는 예약 시작) → 보증서 발행 동의 순서로 출품합니다. 검수용 사진(정면 · 서명부 · 뒷면 · 디테일)을 함께 올리고, 작성 중인 초안은 단계마다 저장돼 이어 쓸 수 있습니다. AI 유사도 검사와 운영자 검수를 통과하면 경매가 열립니다.

<table>
  <tr>
    <th>작품 출품 화면</th>
    <th>출품 4단계 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/08-sell-1-shortform.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/08-sell.gif" width="396" /></td>
  </tr>
</table>

### 🖌 작가 스튜디오

> 내 작품과 경매 상태, 처리할 일을 한곳에서 봅니다. 영상 변환이 실패하면 다시 하거나 파일을 바꾸고, 출품한 경매를 취소하거나 유찰된 작품을 다시 출품합니다. 판매 내역에서 팔린 작품을 ARA로 보내고 송장을 등록합니다.

<table>
  <tr>
    <th>작가 스튜디오 화면</th>
    <th>스튜디오 둘러보기 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/09-studio-dashboard.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/09-studio.gif" width="396" /></td>
  </tr>
</table>

### 📜 디지털 보증서 진위 조회

> 로그인하지 않아도 보증서 번호나 QR로 보증서 앞면 · 뒷면과 전체 소유 이력을 조회합니다. 블록체인 탐색기(Polygonscan)에서 거래를 직접 확인할 수 있고, 지갑 주소 · 회원 ID · 구매가는 공개하지 않습니다. QR 라벨은 PNG로 저장하거나 인쇄합니다.

<table>
  <tr>
    <th>보증서 진위 조회 화면</th>
    <th>보증서 조회 · 뒷면 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/10-certificate-front.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/10-certificate.gif" width="396" /></td>
  </tr>
</table>

### 🗂 소장 작품과 재판매

> 소장 작품과 내 보증서는 블록체인에서 확정된 소유권만 보여 주고, 이전을 기다리는 작품은 따로 표시합니다. 소장 작품은 현재 상태 사진을 올려 다시 검수를 받고 같은 경매 엔진으로 재판매합니다.

<table>
  <tr>
    <th>소장 작품 화면</th>
    <th>재판매 등록 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/10-collection.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/10-collection-resale.gif" width="396" /></td>
  </tr>
</table>

### 🔎 검색 · 작가 페이지

> 작품 제목 · 설명 · 그림 태그로 검색하고 태그로 결과를 좁힙니다. 작가 페이지에서 진행 중 · 지난 경매와 숏폼을 보고 작가를 팔로우합니다.

<table>
  <tr>
    <th>작가 페이지 화면</th>
    <th>검색 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/features/11-artist.png" width="396" /></td>
    <td align="center"><img src="docs/assets/features/11-search.gif" width="396" /></td>
  </tr>
</table>

### 🛡 운영 콘솔

> 운영자는 AI 유사도 근거와 사진 · 영상을 보고 출품을 승인 · 보완 요청 · 반려하고, 실물 검수 · 분쟁 · 결제 문제 · 댓글 신고 · 작가 조명을 처리합니다. 결과 공시와 진행 중 경매도 운영 콘솔에서 관리합니다.

<table>
  <tr>
    <th>작품 검수 화면 (AI 유사도 근거)</th>
    <th>작품 검수 GIF</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/admin/01-reviews.png" width="396" /></td>
    <td align="center"><img src="docs/assets/admin/01-reviews.gif" width="396" /></td>
  </tr>
  <tr>
    <th>결과 공시</th>
    <th>실물 검수</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/admin/05-results.png" width="396" /></td>
    <td align="center"><img src="docs/assets/admin/06-fulfillment.png" width="396" /></td>
  </tr>
</table>

### 📱 모바일 웹

> 모바일에서는 아래 탭(홈 · 숏폼 · 경매 · 마이), 아래 고정 행동 바, 아래 시트 패턴으로 같은 기능을 씁니다.

<table>
  <tr>
    <th>홈</th>
    <th>숏폼</th>
    <th>경매 상세</th>
    <th>입찰 시트</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/mobile/01-home.png" width="190" /></td>
    <td align="center"><img src="docs/assets/mobile/02-shortform.png" width="190" /></td>
    <td align="center"><img src="docs/assets/mobile/04-auction-detail.png" width="190" /></td>
    <td align="center"><img src="docs/assets/mobile/05-bid-sheet.png" width="190" /></td>
  </tr>
</table>

## 🛠 기술 스택

| 분류 | 기술 |
| --- | --- |
| Frontend | <img src="https://img.shields.io/badge/React-19.3.1-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/TypeScript-7.0.2-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-8.3.4-646CFF?style=flat-square&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-4.3.3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/> <img src="https://img.shields.io/badge/TanStack%20Query-5.104.4-FF4154?style=flat-square&logo=reactquery&logoColor=white"/> <img src="https://img.shields.io/badge/Zustand-5.0.15-443E38?style=flat-square"/> <img src="https://img.shields.io/badge/zod-4.6.7-3E67B1?style=flat-square&logo=zod&logoColor=white"/> <img src="https://img.shields.io/badge/hls.js-1.7.3-F9A03C?style=flat-square"/> <img src="https://img.shields.io/badge/STOMP.js-7.5.0-010101?style=flat-square"/> <img src="https://img.shields.io/badge/MSW-3.0.3-FF6A33?style=flat-square&logo=mockserviceworker&logoColor=white"/> |
| Backend | <img src="https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Security-7.1.1-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/> <img src="https://img.shields.io/badge/Hibernate-7.4.5-59666C?style=flat-square&logo=hibernate&logoColor=white"/> <img src="https://img.shields.io/badge/Flyway-12.4.0-CC0200?style=flat-square&logo=flyway&logoColor=white"/> <img src="https://img.shields.io/badge/Gradle-9.8.1-02303A?style=flat-square&logo=gradle&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket-STOMP-010101?style=flat-square"/> |
| AI | <img src="https://img.shields.io/badge/Python-3.14.8-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-0.146.0-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/PyTorch-2.14.1%20CPU-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/CLIP-ViT--B%2F32-412991?style=flat-square"/> <img src="https://img.shields.io/badge/OpenCV-5.0-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/> <img src="https://img.shields.io/badge/pgvector-0.8.2-4169E1?style=flat-square"/> |
| Media | <img src="https://img.shields.io/badge/FFmpeg-7.1.5-007808?style=flat-square&logo=ffmpeg&logoColor=white"/> <img src="https://img.shields.io/badge/HLS-1080p%20%7C%20720p%20%7C%20480p-555555?style=flat-square"/> <img src="https://img.shields.io/badge/Pillow-13.0.0-3776AB?style=flat-square"/> |
| Blockchain | <img src="https://img.shields.io/badge/Solidity-0.8.38-363636?style=flat-square&logo=solidity&logoColor=white"/> <img src="https://img.shields.io/badge/Foundry-1.8.7-1C1C1C?style=flat-square"/> <img src="https://img.shields.io/badge/OpenZeppelin-5.7.0-4E5EE4?style=flat-square&logo=openzeppelin&logoColor=white"/> <img src="https://img.shields.io/badge/ERC--721-Polygon%20Amoy-7B3FE4?style=flat-square&logo=polygon&logoColor=white"/> <img src="https://img.shields.io/badge/web3j-6.1.0-F16822?style=flat-square"/> |
| Database · Messaging | <img src="https://img.shields.io/badge/PostgreSQL-18.6-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-Pub%2FSub-DC382D?style=flat-square&logo=redis&logoColor=white"/> <img src="https://img.shields.io/badge/Amazon%20SNS-FF4F8B?style=flat-square&logo=amazonsns&logoColor=white"/> <img src="https://img.shields.io/badge/Amazon%20SQS-FF4F8B?style=flat-square&logo=amazonsqs&logoColor=white"/> |
| Payment | <img src="https://img.shields.io/badge/Toss%20Payments-SDK%202.9.0-0064FF?style=flat-square"/> |
| Infrastructure | <img src="https://img.shields.io/badge/Amazon%20ECS%20Fargate-FF9900?style=flat-square&logo=amazonecs&logoColor=white"/> <img src="https://img.shields.io/badge/CloudFront-8C4FFF?style=flat-square"/> <img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/> <img src="https://img.shields.io/badge/Amazon%20RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white"/> <img src="https://img.shields.io/badge/ElastiCache-C925D1?style=flat-square"/> <img src="https://img.shields.io/badge/AWS%20KMS-DD344C?style=flat-square"/> <img src="https://img.shields.io/badge/Terraform-1.17.0-844FBA?style=flat-square&logo=terraform&logoColor=white"/> <img src="https://img.shields.io/badge/Jenkins-2.580.1-D24939?style=flat-square&logo=jenkins&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/> |
| Monitoring | <img src="https://img.shields.io/badge/Prometheus-3.15.1-E6522C?style=flat-square&logo=prometheus&logoColor=white"/> <img src="https://img.shields.io/badge/Grafana-13.3.1-F46800?style=flat-square&logo=grafana&logoColor=white"/> <img src="https://img.shields.io/badge/Alertmanager-0.34.2-E6522C?style=flat-square"/> <img src="https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white"/> |
| Test | <img src="https://img.shields.io/badge/Testcontainers-2.0.5-2496ED?style=flat-square"/> <img src="https://img.shields.io/badge/JUnit-6-25A162?style=flat-square&logo=junit5&logoColor=white"/> <img src="https://img.shields.io/badge/Playwright-1.64.1-2EAD33?style=flat-square&logo=playwright&logoColor=white"/> <img src="https://img.shields.io/badge/pytest-9.2.0-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/> <img src="https://img.shields.io/badge/k6-2.3.0-7D64FF?style=flat-square&logo=k6&logoColor=white"/> |

## 🏗 시스템 아키텍처

```mermaid
flowchart TD
    Browser[브라우저] --> CF[CloudFront · www 도메인]
    CF -->|화면| Static[비공개 프론트 S3 · OAC]
    CF -->|가공 미디어| Media[비공개 가공본 S3 · OAC]
    CF -->|/api · /ws| ALB[HTTPS ALB]
    ALB --> Apps["ECS Fargate · 서비스 6개<br/>회원 · 작품 · 경매 · 거래 · 보증서 · AI"]
    Apps --> DB[(RDS PostgreSQL · 서비스별 DB)]
    Apps --> Redis[(ElastiCache Redis · 경매 실시간 전파)]
    Apps -->|Outbox 발행| SNS[SNS · 발행 서비스별 토픽]
    SNS --> SQS[SQS · 소비자별 큐와 DLQ]
    SQS --> Apps
    Apps -->|RunTask| Workers[미디어 워커 · 체인 워커]
    Workers --> Store[비공개 S3 · KMS · Polygon Amoy RPC]
    Agent[VPC Prometheus 에이전트] -->|사설 metrics 수집| Apps
    Agent -->|원격 쓰기 · TLS · Basic 인증| Monitor[Prometheus · Grafana · Alertmanager]
    Apps --> CW[CloudWatch Logs]
```

- **도메인별 서비스 분리**: Spring Boot 서비스 5개(회원 · 작품 · 경매 · 거래 · 보증서)와 FastAPI AI 서비스가 각자 ECS Fargate 서비스로 독립 배포됩니다. 미디어 변환과 블록체인 기록은 작업이 있을 때만 `RunTask`로 띄우는 워커가 맡습니다.
- **데이터 소유권**: 서비스마다 자기 DB만 씁니다. 다른 서비스 DB를 직접 조회하거나 JOIN하지 않고, API 호출이나 이벤트로 받은 사본을 씁니다.
- **동기 호출**: 응답이 바로 필요한 호출(입찰 보증금 잠금, 출품 작품 스냅샷, 보증서 소유권 조회)만 Cloud Map 사설 DNS + 경로 전용 서비스 토큰으로 부릅니다.
- **비동기 이벤트**: 나머지 연동은 Transactional Outbox → SNS → 소비자별 SQS · DLQ로 주고받고, 소비자는 중복 · 순서 역전을 전제로 처리합니다.
- **같은 출처**: CloudFront가 화면과 `/api/*` · `/ws/*`를 한 도메인으로 묶어 서비스마다 CORS를 열지 않고 쿠키 · 실시간 연결 경로를 통일했습니다.
- **계약 우선**: 서비스 간 API · 이벤트는 서비스 간 계약에 OpenAPI · JSON Schema로 먼저 정의하고 구현했습니다.

## 🗄 데이터 설계

RDS PostgreSQL 18.6 한 대에 서비스별 DB와 계정을 따로 두고, 스키마는 서비스마다 Flyway로 관리했습니다. 적용한 마이그레이션은 고치지 않고 새 마이그레이션을 추가했습니다.

| 서비스 | 주요 데이터 |
| --- | --- |
| 회원 | 회원 · 인증 세션(Refresh 해시) · 이메일 인증 · 작가 팔로우 · Outbox |
| 작품 · 숏폼 | 작품 · 미디어 원본/가공본 · 검수 · 댓글 · 좋아요 · 알림함 · Outbox |
| 경매 | 경매 · 입찰 이력 · 입찰 보증금 기록 · 결과 공시 · 작품 · 판매자 스냅샷 · 관심 경매 · Outbox |
| 거래 · 결제 | 주문 · 결제 · 포인트 지갑 · 복식부기 원장 · 정산 · 분쟁 · Outbox |
| 보증서 | 보증서 · 소유 이력 · 수탁 지갑(KMS 암호화 키) · 체인 작업 |
| AI | 작품 이미지 임베딩(pgvector) · 유사도 검사 결과 · 취향 · 피드 세션 |



## 📡 API · 이벤트 명세

서비스 간 API와 이벤트는 구현보다 먼저 계약으로 정했습니다. 화면에서 부르는 API는 서비스마다 OpenAPI 문서로, 이벤트는 JSON Schema와 처리 규칙 문서로 관리했습니다.

| 영역 | 대표 기능 |
| --- | --- |
| 회원 | 회원가입(이메일 인증) · 로그인 · 토큰 갱신 · 로그아웃 · 비밀번호 재설정 · 닉네임 변경 · 작가 팔로우 · JWKS 공개키 |
| 작품 · 숏폼 | 출품 초안 · 서명 URL 업로드 · 검수 요청 · 숏폼 피드 · 좋아요 · 댓글 · 검색 · 알림함 · 운영 검수 |
| 경매 | 출품 경매 조건 · 입찰 · 목록 · 상세 · 입찰 내역 · 내 입찰 · 내 출품 · 결과 공시 · 관심 경매 · 취소 · 다시 출품 · 재판매 · 실시간(STOMP) |
| 거래 · 결제 | 낙찰 결제 · 결제 승인 · 웹훅 · 포인트 충전 · 출금 · 주문 · 구매 확정 · 이상 신고 · 정산 · 입찰 보증금 잠금 · 해제(내부) |
| 보증서 | 공개 진위 조회 · 내 보증서 · 소장 작품 · 지갑 · 소유권 조회(내부) |
| AI | 개인 추천 피드 · 홈 추천 · 비슷한 작품 · 취향 저장 · 작가 노출 통계 |

| 이벤트 | 발행 → 소비 | 용도 |
| --- | --- | --- |
| `ArtworkInspectionRequested` · `ArtworkInspectionCompleted` | 작품 ⇄ AI | 출품 사진 유사도 검사 요청과 결과 |
| `ArtworkStatusChanged` | 작품 → 경매 | 검수 통과로 공개되면 경매 시작, 반려 · 숨김이면 취소 · 보류 |
| `ArtworkResaleReviewed` | 작품 → 경매 | 재판매 현재 상태 사진 검수 결과 |
| `AuctionWon` | 경매 → 거래 · 작품 | 낙찰 주문 생성, 보증금 이관, 낙찰 알림 |
| `BidOutbid` | 경매 → 작품 | 밀린 입찰자에게 상회 알림 |
| `PaymentConfirmed` · `PaymentExpired` · `OrderCanceled` | 거래 → 경매 | 결과 공시를 결제 완료 · 미결제 · 거래 취소로 |
| `CertificateIssuanceRequested` · `PurchaseConfirmed` | 거래 → 보증서 | 실물 검수 통과 후 보증서 발행, 구매 확정 후 이전 |
| `MemberWalletProvisioningRequested` | 회원 → 보증서 | 가입한 회원의 수탁 지갑 생성 |

## 🔬 핵심 기술 상세

### 실시간 경매 엔진

입찰 · 최고가 · 마감 시각의 기준은 PostgreSQL 한 곳이고, Redis는 화면 전파 통로로만 씁니다.

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 입찰 트랜잭션 | 경매 행을 `SELECT ... FOR NO KEY UPDATE`로 잠근 짧은 트랜잭션 안에서 상태 · 서버 시각 · 금액 · 본인 입찰 제한을 검증하고, 입찰 · 최고가 · 순서 번호 · 마감 연장 · 보증금 상태 · Outbox를 함께 저장. 마감 판정은 잠금을 얻은 뒤의 DB 시각으로 함 |
| 인기 경매 격리 | 같은 경매를 기다리는 요청은 서버 안 경매별 대기 줄에서 DB 연결 없이 기다리고, 연결을 쥐고 행 잠금을 기다리는 요청은 경매당 하나만 둠. 대기 줄 + 행 잠금 합계 2초 상한 |
| 숨은 잠금 대기 해소 | `FOR UPDATE`가 보증금 행 INSERT의 외래 키 검사(`FOR KEY SHARE`)와 부딪혀 연결 풀이 막히던 문제를 스레드 덤프로 찾아 `FOR NO KEY UPDATE`로 바꿈. 한 경매에 입찰이 몰린 동안 **상관없는 경매의 입찰 응답 중간값 1,708ms → 72ms**, 평균 사용 연결 4.92개 → 1.36개 |
| 입찰 보증금 사가 | 거래 서비스 보증금 잠금 전에 보증금 기록을 `PENDING`으로 먼저 커밋하고 지우지 않음. 응답이 없으면 같은 멱등키로 재요청하거나 정리 작업이 해제해 잠금이 새지 않게 함. 밀린 입찰의 해제는 커밋 후 전용 스레드가 성공할 때까지 재시도 |
| 실시간 전파 | STOMP over WebSocket. 경매를 바꾼 트랜잭션이 **커밋된 뒤에만** 전파하고, 메시지에 경매 버전을 실어 화면은 더 큰 버전만 반영. 태스크 사이 전달은 Redis Pub/Sub, 밀린 사람에게만 개인 알림 |
| 마감 처리 | 1초마다 마감 대상을 `SKIP LOCKED`로 선점하고, 같은 행 잠금 안에서 최신 마감 시각을 다시 확인해 낙찰 결과와 `AuctionWon`을 한 번만 생성 |
| 장애 보정 | 서버가 멈췄거나 거래 서비스가 죽어 아무도 입찰할 수 없던 시간만큼 진행 중 경매의 마감을 미룸(최소 5분 남김). 장애 중에 마감 시각이 지난 경매를 그대로 낙찰시키지 않음 |

**마감 몰림 부하 검증 (k6, 로컬)**: 회원 200명이 마감 90초 전부터 초당 20번 입찰했습니다.

| 확인 항목 | 결과 |
| --- | --- |
| 입찰 유실 | k6가 받은 수락 13,546건 = DB 입찰 13,546건. 순번 빈틈 · 금액 역전 0건 |
| 마감 연장 상한 | 원래 마감 + 정확히 10분에서 멈춤. 상한 이후 약 2,400건이 더 들어와도 늘지 않음 |
| 마감 확정 | 마감 시각 0.88초 뒤 낙찰 확정, 결과 1건 · `AuctionWon` 1건, 마감 뒤 수락된 입찰 0건 |
| 보증금 | 낙찰자 1건만 묶이고 나머지 13,545건 해제, 결과를 모르는 `PENDING` 0건 |

dev 환경에서도 출품 → 작품 공개 이벤트로 경매 시작 → 두 회원 입찰과 보증금 잠금 · 해제 → 실시간 전파 → 마감 1.2초 뒤 낙찰 확정까지 한 바퀴를 확인했습니다.

### 이벤트 기반 서비스 연동

| 핵심 구현 | 적용 내용 |
| --- | --- |
| Transactional Outbox | 업무 데이터 변경과 Outbox 기록을 같은 DB 트랜잭션에 저장. 발행 루프가 `FOR UPDATE SKIP LOCKED`로 선점해 SNS로 보내고, SNS가 메시지 ID를 돌려준 뒤에만 발행 완료로 기록 |
| 소비자별 큐 · DLQ | 발행 서비스별 SNS 토픽 → 소비자별 SQS(`eventType` 필터) · DLQ. 한 소비자의 장애가 다른 소비자에게 번지지 않음 |
| 중복 · 순서 역전 처리 | 소비자별 `eventId` 처리 기록(`processed_event`)과 `aggregateVersion` · 상태 전이 검증을 업무 변경과 한 트랜잭션에 저장 |
| 실패 분류 | 정상 처리 후에만 메시지 삭제. 처리할 수 없는 메시지는 바로 DLQ로, 일시 오류는 받은 횟수에 따라 늦춰 다시 받음. 오래 못 보낸 이벤트는 경보 지표로 알림 |
| 차선 분리 | 작품 서비스는 업무 이벤트와 행동(시청 · 좋아요) 이벤트의 발행 차선을 나눠 작품 숨김 반영 지연을 6분 → 1.2초로 줄임 |

### 숏폼 미디어 파이프라인

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 직접 업로드 | 브라우저가 S3 서명 URL로 직접 올리고, 업로드 확인 때 파일 서명까지 검사. 사진 30MB · 영상 200MB 상한 |
| 요청 시 워커 실행 | 작품 API가 15초마다 작업 큐를 보고 ECS `RunTask`로 미디어 워커를 띄움. 실패하면 1분부터 최대 15분까지 늘려 쉬고, 5회 실패하면 DLQ |
| 영상 변환 | 60초 이하 세로 영상을 9:16으로 자르고 FFmpeg 한 번으로 HLS 1080p · 720p · 480p 생성. HDR(HLG · PQ) 영상은 SDR로 톤 매핑. 1080p 60초 영상 41.3초 처리(2 vCPU) |
| 사진 가공 | 긴 변 2,048px WebP와 960px 썸네일을 만들고 EXIF · 위치 정보 제거 |
| 공개 조건 | 미디어 준비 · AI 검사 완료 · 운영 검수 승인을 작품 버전별로 DB CHECK 제약이 지켜, 늦게 도착한 결과가 공개 상태를 바꾸지 못하게 함 |
| 조회수 집계 | Redis 없이 DB에 묶어 쓰고 과부하 시 429로 끊어, 재생 보고 처리량 초당 120건 → 1,060건, 과부하 중 다른 API 지연 4.1초 → 43ms (k6) |

### AI 유사도 검사와 개인 추천

외부 AI API를 부르지 않고 CPU에서 도는 CLIP ViT-B/32(512차원) 임베딩과 PostgreSQL pgvector로 구현했습니다.

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 사진 전처리 | OpenCV로 사진 속 가장 큰 사각형(작품)을 찾아 원근을 보정한 뒤 임베딩. 작품이 사진 면적의 25% 미만이면 재촬영 요청 |
| 유사도 검사 | pgvector 코사인 상위 5개를 보고 0.90 이상이면 도용 의심으로 운영자 검수에 근거를 넘김. 명화 참조 199장의 합성 변형 정답셋에서 F1 0.988, 오탐률 0.11%. 검사 1건 p50 283ms |
| 개인 추천 | 시청 · 좋아요 행동에 14일 반감기를 적용해 기준 작품을 최대 20개 고르고, 평균 벡터 하나 대신 후보마다 가장 가까운 기준 작품 3개로 취향 유사도를 계산. 같은 작가 연속을 막고 탐색 자리를 둠 |
| 추천 평가 | 합성 사용자 6종 × 20명 기준 Hit@10 91%(최신순 13%), 소수 취향 포함률 30.5%(평균 벡터 방식 6%) |
| 콜드 스타트 | 가입 때 재료와 마음에 드는 작품 3점을 골라 첫 피드를 만듦 |

### 결제와 원장

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 토스페이먼츠 연동 | 결제 승인에 멱등키를 붙이고, PG 호출 중에는 DB 잠금을 잡지 않음. 결제 금액은 서버가 고정하고 다르면 거절. 응답이 없으면 "결과 모름"으로 두고 조회 API로 확정, 웹훅도 조회로 다시 확인 |
| 복식부기 원장 | 차변 · 대변 합계가 맞아야 기록하고, 정정은 보정 분개로만 남김. 분개 멱등키는 UNIQUE |
| 입찰 보증금 API | 같은 보증금 키는 처음 결과를 그대로 돌려주고, 경매당 회원별 잠긴 보증금은 부분 UNIQUE로 1건만 허용. 잠금 대기 300ms를 넘으면 503. 로컬 k6에서 초당 150 입찰 P95 107ms, SQL 19번 → 14번으로 한계 처리량 약 20% 개선 |
| 결제 기한 · 몰수 | 기본 24시간. 기한이 지나면 보증금을 몰수해 판매자에게 지급하고, 낙찰을 늦게 받았거나 서버가 멈춘 시간만큼은 기한을 자동으로 늘림 |
| 동시성 검증 | 같은 결제 승인을 동시에 6번 보내도 PG 승인 1번 · 결제 완료 1번. 행 잠금을 빼면 테스트가 실패하는 것까지 확인 |

### 블록체인 디지털 보증서

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 컨트랙트 | OpenZeppelin 기반 ERC-721 `AraCertificate`(Polygon Amoy 테스트넷). 작품과 토큰은 1:1이고, 운영 지갑만 발급 · 이전할 수 있는 수탁 모델. approve 차단, `Ownable2Step` 운영 지갑 교체 |
| 지갑 없는 사용자 | 회원가입 이벤트를 받아 회원별 수탁 지갑을 만들고, 개인키는 AWS KMS로 암호화해 저장. 사용자는 지갑 · 민팅을 몰라도 보증서를 받음 |
| 발급 · 이전 흐름 | 거래의 실물 검수 통과 · 구매 확정 이벤트 → 보증서 DB에 체인 작업 기록 → 작업이 있을 때만 ECS `RunTask`로 체인 워커 실행 |
| 트랜잭션 정합성 | 서명 주소별 60초 lease로 nonce를 직렬로 관리. 서명한 트랜잭션을 먼저 DB에 커밋한 뒤 전송하고, 타임아웃이면 영수증부터 조회해 같은 바이트만 다시 보냄(재서명 없음). `finalized` 블록에 포함돼야 확정 |
| 공개 조회 · QR | 로그인 없는 진위 조회와 소유 이력, QR 인코더를 직접 구현해 라벨 PNG 저장 · 인쇄, 카메라 QR 판독 |

### 인증과 보안

| 핵심 구현 | 적용 내용 |
| --- | --- |
| JWT | RS256으로 발급하고 공개키를 JWKS(`kid`)로 배포해 각 서비스가 직접 서명을 검증. Access 15분, Refresh 최대 14일 |
| Refresh 교체 | 쓸 때마다 교체하고 DB에는 해시만 저장. 재사용을 감지하면 그 세션을 폐기. `HttpOnly; Secure; SameSite=Lax` 쿠키로만 전달 |
| CSRF · CORS | 쿠키와 헤더를 대조하는 CSRF 토큰, 정확한 Origin만 허용 |
| 비밀번호 | Argon2id(OWASP 권고 파라미터). 해시 계산을 프로세스당 동시 1개로 제한해 로그인 폭주가 서버를 막지 않게 함 |
| 요청 제한 | 로그인은 계정별 15분 10회 · IP별 1분 60회. IP는 해시로만 저장 |
| 비밀번호 재설정 | 일회용 토큰의 해시만 저장하고, 계정 유무와 상관없이 같은 응답을 줘 계정 존재를 노출하지 않음 |

### 인프라 · CI/CD · 관측

| 핵심 구현 | 적용 내용 |
| --- | --- |
| IaC | Terraform으로 VPC(2 AZ, 공개 · 앱 사설 · DB 격리 서브넷), ECS, RDS, ElastiCache, SNS/SQS, CloudFront, KMS를 관리 |
| CI/CD | GitLab Webhook → Jenkins가 변경 경로로 대상 서비스를 고름 → 테스트(Testcontainers) → 앱 · Flyway 이미지를 ECR에 push → Flyway를 일회성 태스크로 먼저 실행 → 새 Task Definition 배포 → `/health/ready` 확인, 실패하면 이전 리비전으로 롤백 |
| 배포 소유권 분리 | Terraform은 실행 템플릿, Jenkins는 실제 배포 리비전을 맡아 인프라 apply가 최신 배포를 과거 이미지로 되돌리지 않게 함. 이미지는 digest로 고정 |
| 관측 | VPC 안 Prometheus 에이전트가 앱 `/metrics`를 사설로 수집해 외부 모니터링 서버로 원격 쓰기. Grafana 대시보드, Alertmanager → Mattermost 경보, CloudWatch Logs |
| 업무 지표 | 미발행 Outbox, 오래 남은 보증금 해제 대기, 보증금 요청 결과, 마감 지연처럼 업무 정합성을 보는 지표를 서비스가 직접 노출 |

### 프론트엔드

| 핵심 구현 | 적용 내용 |
| --- | --- |
| 목업 우선 개발 | MSW로 전체 화면을 Figma 시안대로 먼저 만들고, 각 도메인이 계약에 맞춰 실제 API로 하나씩 전환 |
| 계약 검증 | API 응답을 계약에 맞춘 zod 스키마로 검증하고 타입은 스키마에서 추론 |
| 실시간 반영 | 경매 메시지와 조회 응답 모두 더 큰 경매 버전만 반영하고, 재접속하면 최신 상태를 다시 조회 |
| 숏폼 재생 | hls.js로 화질을 자동 선택하는 HLS 재생 |
| 반응형 | 데스크톱 1440px · 모바일 375px 화면을 따로 설계하고 Playwright E2E로 확인 |


## 🙋 담당한 역할

경매 도메인의 백엔드와 관련 프론트엔드를 담당했습니다. 입찰, 보증금, 마감 처리와 실시간 전파를 구현하고 거래·작품 담당자와 서비스 간 계약을 조율했습니다. 설계 비교와 코드 검토, 구현과 테스트에는 Claude Code를 함께 활용했습니다.

## 🔬 문제 해결과 핵심 기술

> 아래 검증은 로컬 또는 개발 환경의 작업 기록을 바탕으로 합니다.

### 1. 한 경매에 몰린 입찰이 다른 경매까지 막는 문제

**문제**  
같은 경매의 입찰은 DB 행을 잠그고 순서대로 처리했습니다. 요청이 몰리면 잠금을 기다리는 요청이 DB 연결을 붙잡아 연결 풀이 가득 차고, 다른 경매의 입찰이나 마감 처리까지 연결을 기다릴 수 있었습니다.

**해결 과정**

1. 연결 획득 대기와 점유 시간을 기록하며 수정 전 동작을 확인했습니다. 연결 대기 시간만 줄이면 다른 경매의 요청까지 일찍 실패할 수 있었습니다.
2. 서버 안에 경매별 대기 줄을 두어 같은 경매의 요청이 DB 연결을 잡기 전에 순서를 기다리도록 했습니다.
3. 빌드가 멈춘 상황을 스레드 덤프로 확인해 보증금 기록의 외래 키 검사와 경매 행 잠금이 충돌하는 지점을 찾았습니다.
4. 외래 키 제약은 유지하면서 경매 행 잠금 모드를 조정하고, 대기 시간에도 상한을 두었습니다.

**결과**  
로컬 비교에서 입찰이 몰린 경매와 무관한 경매의 응답 지연과 연결 점유가 줄었습니다. 잠긴 경매가 다른 경매를 막지 않는 상황을 검증하는 테스트도 추가했습니다.

### 2. 같은 요청이 엇갈릴 때 보증금 기록이 사라지는 문제

**문제**  
같은 멱등키를 가진 두 요청 중 하나는 잔액 부족으로 실패하고 다른 하나는 거래 서비스에서 보증금 잠금에 성공할 수 있었습니다. 실패한 요청이 보증금 기록을 지워 버리면 실제로 묶인 보증금을 복구 작업에서 찾지 못할 위험이 있었습니다.

**해결 과정**  
거래 서비스를 호출하기 전에 보증금 요청을 `PENDING` 상태로 기록하고, 잔액 부족이더라도 기록을 삭제하지 않도록 변경했습니다. 아직 대기 중인 기록만 조건부로 해제 대기 상태로 바꾸고, 다른 요청이 이미 입찰을 확정했다면 먼저 확정된 결과를 따르도록 했습니다.

**결과**  
요청 결과가 엇갈려도 외부 서비스에 남았을 수 있는 보증금의 처리 근거를 보존하도록 했습니다. 같은 키의 경합과 거절 시 경매 상태를 확인하는 테스트를 추가했습니다.

### 3. 작품 제출과 경매 조건 저장 사이의 실패

**문제**  
작품 제출이 먼저 성공하고 경매 조건 저장이 실패하면, 작품은 공개되었지만 연결된 첫 경매가 없는 상태가 생길 수 있었습니다. 두 서비스는 하나의 DB 트랜잭션으로 묶여 있지 않았습니다.

**해결 과정**  
작품 제출을 되돌리는 보상 방식과 저장 순서를 바꾸는 방식을 비교했습니다. 브라우저가 중간에 종료되면 보상이 실행되지 않을 수도 있어, 남아 있어도 공개되지 않는 경매 조건을 먼저 저장하고 성공한 경우에만 작품을 제출하도록 계약을 바꿨습니다. 보완 요청 후 재제출할 때도 같은 순서를 지나는지 확인해 작품 담당자와 필요한 스냅샷 응답을 맞췄습니다.

**결과**  
서비스 간 저장 순서를 조정해 작품만 먼저 공개되는 틈을 줄이고, 관련 API 계약과 재제출 경로를 함께 정리했습니다.

### 4. 커밋된 입찰만 화면에 실시간 반영하기

**문제**  
입찰 결과를 여러 사용자에게 바로 보여 주되, DB 트랜잭션이 롤백된 입찰이 화면에 표시되어서는 안 됐습니다. 메시지를 놓친 화면이 동시에 상세를 재조회하면 서버에 요청이 몰릴 가능성도 있었습니다.

**해결 과정**  
경매 변경 이벤트를 트랜잭션 커밋 이후 발행하고, 메시지에 해당 버전의 경매 상태를 담았습니다. 화면은 더 큰 버전만 반영하도록 해 오래된 메시지가 최신 상태를 덮어쓰지 않게 했습니다. 이후 다음 메시지가 오지 않을 수 있는 시작·보류 상황은 예약 시각에 한 번 다시 조회하도록 보완했습니다.

**결과**  
커밋 이후의 경매 변경을 WebSocket으로 전달하고 화면의 버전을 비교하는 흐름을 구현했습니다. 개발 환경에서 보안 연결과 인증되지 않은 연결의 거절도 확인했습니다.

## 📝 회고

**잠금 범위와 기다리는 위치까지 살피기**  
경매 행을 잠그는 것만으로 동시성 문제를 다뤘다고 생각하기 쉬웠지만, 같은 요청이 연결을 붙잡고 기다리면서 다른 경매에도 영향을 줄 수 있었습니다. 외래 키 검사처럼 눈에 잘 보이지 않는 잠금도 스레드 덤프와 측정으로 확인해야 한다는 점을 배웠습니다.

**실패했을 때 남는 상태를 먼저 생각하기**  
거래 서비스에 이미 반영됐을 수 있는 보증금 기록을 지우면 나중에 복구할 근거가 사라집니다. 작품 제출과 경매 저장도 중간 실패 시 무엇이 남는지 비교한 뒤 순서를 정했습니다. 서비스가 나뉜 작업에서는 성공뿐 아니라 실패 후의 상태까지 설계해야 했습니다.

**다음 메시지가 오지 않는 경우까지 확인하기**  
실시간 화면이 다음 메시지로 회복된다는 설계에는 다음 메시지가 온다는 전제가 있었습니다. 시작과 보류처럼 후속 메시지가 없을 수 있는 상태를 다시 살피며, 회복 조건을 상태별로 확인하는 기준을 얻었습니다.
