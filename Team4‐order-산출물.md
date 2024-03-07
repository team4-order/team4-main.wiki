------
# 💡프로젝트 기획서

## **목차**

### 프로젝트 개요

#### 프로젝트 명

Team4-order / OMS 프로젝트 

#### 프로젝트 기간

2024-03-04 ~ 2024-04-24

#### 프로젝트 참여 인원

[Team4] 4명

> 전승민 [TL] 김민성 [AC]  윤채영 [PM]  박민희 [GM] 

#### 추진 배경

현재 기업은 수동적인 주문 처리 및 재고 관리로 인해 실시간 데이터 업데이트와 효율적인 관리가 어려워, 주문 처리 속도 및 재고 문제가 발생하고 있습니다. 이에 따라 신속한 고객 응대와 효율적인 공급망 관리를 위해 주문 처리 및 재고 관리 자동 운영 시스템을 개발하고자 합니다.

#### 목적

공급망을 효과적으로 관리하는 주문 관리 페이지를 개발하여 업무 효율성 향상과 정확하고 신속한 주문 처리, 자동화된 재고 관리를 통한 실시간 모니터링 및 재고 부족 예방을 목표로 한다. 이를 통해 기업의 경쟁력을 향상시키고, 팀원들이 협업과 커뮤니케이션에서 최상의 성과를 달성하는 것이 핵심 목표이다.

#### 프로젝트 대상

1. 다양한 채널과 업무를 관리하는 다 업종 사업체
2. 대규모 주문과 다양한 이슈가 있는 오픈마켓 등 판매업체
3. 인건비 절감과 효율적인 주문 관리를 필요로 하는 사용자

#### 프로젝트 예상 비용 (TBD)

|지출 항목      |비용      |비용 유형      |
|--------------|----------|---------------|
|AWS|300,000|클라우드|
|인력|8,000,000|인력|



### 주요 내용

#### 실행 계획(WBS)

1. 2024-03-04 ~ 2024-03-08
    1. 프로젝트 기획서
    2. 요구사항 정의 등등…
2. 2024-03-11 ~ 2024-03-15
    1. 화면설계
    2. A 파트 만들기
    3.  WBS 작성
3. 2024-03-18 ~ 2024-03-22
    1. 시스템 아키텍처, ERD 작성
    2. 개발 시작
    

### 혜택/이익

- 사용자는 자동화된 소프트웨어를 사용함으로 써, 적은 인건비로 물류의 이동을 확인하며 처리할 수 있다.

### 기대 효과

- 효율성 개선: 시스템이 주문을 처리하는 데 걸리는 시간을 줄이고, 자동화된 프로세스를 도입하여 인력 및 시간을 절약할 수 있는 방안을 고려한다.
- 보안 강화: 데이터 보안을 강화하고, 안전한 운영을 위한 복구 시스템을 구축하여 시스템 안전성을 고려한다.
- 고객 서비스 향상: 주문 상태를 실시간으로 추적하고, 고객에게 주문 처리 상태를 알리는 기능을 강화하여 고객 만족도를 높인다.

---------

# 💡 요구사항 정의서

### 사용자(기업)

- **회원 가입 기능:** 사용자는 자체 사이트에서 회원가입 할 수 있어야 함~~
- **로그인 기능:** 사용자는 자체 사이트에서 로그인할 수 있어야 함~~
- **결제 입력 기능:** 유료 페이지로 사용자가 카카오페이 QR코드로 결제를 할 수 있어야 함 <br></br>
(사용 기한을 결정해서 결제하는 방법도 있다 / 회원가입 도중에 카드 정보 입력)
- **탈퇴 기능:** 사용자는 자체 사이트에서 자신의 사업자 정보를 삭제할 수 있어야 함

- **재고 관리 기능:** 제품의 재고를 관리하고 실시간으로 추적할 수 있어야 함
- **주문 관리 기능:** 사용자가 주문을 관리할 수 있어야 함
- **주문 조회 기능:** 사용자가 자신의 주문을 조회할 수 있어야 함
- **주문 취소 기능:** 사용자가 주문을 취소할 수 있어야 함
- **고객 관리 기능:** 고객 정보를 저장하고 관리할 수 있어야 함
- **주문 관리자 기능:** 관리자가 주문을 검토하고 처리할 수 있는 기능이 필요함
- **배송 처리 기능:** 주문된 제품을 배송하고 배송 상태를 추적할 수 있어야 함
- **주문 알림 기능:** 주문 상태 변경 시 이메일 또는 푸시 알림을 보낼 수 있어야 함
- **주문 히스토리 기능:** 주문 히스토리를 조회할 수 있어야 함
- **할인 및 프로모션 관리 기능:** 할인 코드를 사이트에 적용하고 프로모션을 관리할 수 있어야 함

### 관리자(기업 관리 권한)

- 로그인 기능: 관리자 권한으로 로그인 가능해야 함
- 사용자 리스트 확인 기능: 관리자는 어떤 기업이 서비스를 사용하고 있는지 확인할 수 있어야 함
- 게시판 기능: 사용자의 불만, 건의 사항을 게시판으로 확인 가능해야 함

### 공통

- API 기능: 외부 서비스나 애플리케이션에서 주문 관련 데이터를 호출할 수 있는 API가 필요함
- 보안 기능: 사용자 및 주문 데이터의 보안을 유지하기 위한 보안 기능이 필요함

---------

# 💡 화면 설계서

## 메뉴 구성도
[메뉴 구성도 Draw.io url](https://drive.google.com/file/d/1cb9fsX34R23Ddas5cwUU5vilhxbYApjM/view?usp=sharing)

## 메뉴 목록

# 💡 시스템 구성도
24-03-07 진행 중..
- https://drive.google.com/file/d/1MHLzWSIlHsOWa5v96wynSAiFgIxOqX3V/view?usp=sharing
------

# 💡 ERD
<details>
  <summary>sql 정보 확인하기</summary>

```
CREATE TABLE `배송` (
	`delivery_number`	varchar(30)	NOT NULL,
	`delivery_update`	varchar	NULL,
	`order_number`	varchar(50)	NULL
);

CREATE TABLE `상품` (
	`Key`	varchar(30)	NOT NULL,
	`goods_situation`	varchar(100)	NULL,
	`goods_introduce`	varchar(500)	NULL,
	`quantity`	long	NULL,
	`member_number`	varchar(30)	NOT NULL
);

CREATE TABLE `주문` (
	`order_number`	varchar(50)	NULL,
	`member_number`	varchar(30)	NOT NULL
);

CREATE TABLE `질문` (
	`question_number`	int	NOT NULL,
	`question_title`	varchar(100)	NULL,
	`question_detail`	varchar(1000)	NULL,
	`question_views`	int	NULL,
	`member_number`	varchar(30)	NOT NULL
);

CREATE TABLE `결제` (
	`payment_number`	varchar(30)	NOT NULL,
	`Field`	boolean	NULL,
	`Field2`	VARCHAR(255)	NULL,
	`member_number`	varchar(30)	NOT NULL
);

CREATE TABLE `답변` (
	`answer_number`	varchar(30)	NOT NULL,
	`answer_detail`	varchar(1000)	NULL,
	`Key2`	varchar(30)	NOT NULL
);

CREATE TABLE `회원` (
	`member_number`	varchar(30)	NOT NULL,
	`member_name`	varchar(30)	NULL,
	`member_password`	varchar(50)	NULL,
	`business_number`	varchar(20)	NULL,
	`role`	varchar(10)	NULL,
	`Field7`	varchar(150)	NULL
);

CREATE TABLE `태그` (
	`Field`	varchar(30)	NULL,
	`member_number`	varchar(30)	NOT NULL
);

CREATE TABLE `주문 상품` (
	`order_number`	varchar(50)	NULL,
	`goods_number`	varchar(30)	NOT NULL,
	`quantity`	long	NOT NULL
);

CREATE TABLE `Untitled` (
	`Key`	VARCHAR(255)	NOT NULL,
	`Key2`	varchar(30)	NOT NULL,
	`Field`	varchar(30)	NULL
);

ALTER TABLE `배송` ADD CONSTRAINT `PK_배송` PRIMARY KEY (
	`delivery_number`
);

ALTER TABLE `상품` ADD CONSTRAINT `PK_상품` PRIMARY KEY (
	`Key`
);

ALTER TABLE `주문` ADD CONSTRAINT `PK_주문` PRIMARY KEY (
	`order_number`
);

ALTER TABLE `질문` ADD CONSTRAINT `PK_질문` PRIMARY KEY (
	`question_number`
);

ALTER TABLE `결제` ADD CONSTRAINT `PK_결제` PRIMARY KEY (
	`payment_number`
);

ALTER TABLE `답변` ADD CONSTRAINT `PK_답변` PRIMARY KEY (
	`answer_number`
);

ALTER TABLE `회원` ADD CONSTRAINT `PK_회원` PRIMARY KEY (
	`member_number`
);

ALTER TABLE `태그` ADD CONSTRAINT `PK_태그` PRIMARY KEY (
	`Field`,
	`member_number`
);

ALTER TABLE `주문 상품` ADD CONSTRAINT `PK_주문 상품` PRIMARY KEY (
	`order_number`,
	`goods_number`
);

ALTER TABLE `Untitled` ADD CONSTRAINT `PK_UNTITLED` PRIMARY KEY (
	`Key`
);

ALTER TABLE `태그` ADD CONSTRAINT `FK_회원_TO_태그_1` FOREIGN KEY (
	`member_number`
)
REFERENCES `회원` (
	`member_number`
);

ALTER TABLE `주문 상품` ADD CONSTRAINT `FK_주문_TO_주문 상품_1` FOREIGN KEY (
	`order_number`
)
REFERENCES `주문` (
	`order_number`
);

ALTER TABLE `주문 상품` ADD CONSTRAINT `FK_상품_TO_주문 상품_1` FOREIGN KEY (
	`goods_number`
)
REFERENCES `상품` (
	`Key`
);


```
![주문 ERD](https://github.com/team4-order/team4-main/assets/125641153/bff2a45b-f9bc-4979-9461-6360e813b010)

</details>