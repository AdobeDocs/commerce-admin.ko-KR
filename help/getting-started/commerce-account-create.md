---
title: Commerce 계정 만들기 및 액세스
description: '[!DNL Commerce] 계정을 만들고, Adobe ID으로 로그인하고, MAGE ID를 연결하고, 암호를 재설정하고, 신뢰할 수 있는 사용자와 계정 액세스를 공유하는 방법에 대해 알아봅니다.'
badgePaas: label="PaaS만" type="Informative" url="https://experienceleague.adobe.com/ko/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce 온 클라우드 프로젝트(Adobe 관리 PaaS 인프라) 및 온프레미스 프로젝트에만 적용됩니다."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# [!DNL Commerce] 계정 만들기 및 액세스

클라우드 인프라 또는 온프레미스에 배포된 Adobe Commerce 프로젝트의 경우 [!DNL Commerce] 계정은 Adobe Commerce 서비스 관리를 위한 중앙 액세스 지점입니다. 계정 대시보드에서 구독을 보고, [!DNL Commerce] 서비스 API 키를 관리하고, 이전 청구 정보를 검토하고, 조직의 다른 사용자와 공동 작업할 수 있습니다.

[!DNL Commerce] 계정에 액세스하면 두 개의 식별자가 포함됩니다.

- Adobe ID: [!DNL Commerce] 계정에 로그인하는 데 사용하는 로그인입니다.
- MAGE ID: [!DNL Commerce] 계정의 식별자 및 해당 권한. 계정이 만들어지고 Adobe ID에 연결되면 생성됩니다.

이 항목은 다음 작업에 유용합니다.

- [!DNL Commerce] 계정을 만들고 로그인하여 암호를 다시 설정합니다.
- 일반적인 상황에서의 [Adobe ID 및 MAGE ID 시나리오](#adobe-id-and-mage-id-scenarios)를 이해합니다.
- [!DNL Commerce] 조직을 찾는 방법을 포함하여 [계정 소유권 및 라이선스](#account-ownership-and-licenses)가 액세스 및 지원 권한에 어떤 영향을 미치는지 확인하세요.
- 계정에 대한 액세스 권한을 공유합니다.

[첫 번째 지원 사례를 제출](https://experienceleague.adobe.com/ko/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)하거나 특정 상점 외부에서 Adobe Commerce 관계를 관리하려면 [!DNL Commerce] 계정을 만들거나 액세스하세요.

[[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)에서 [!DNL Commerce] 계정에 액세스하세요. 사용할 수 있는 정보 및 서비스는 계정 소유권, 권한 및 조직의 권한에 따라 다릅니다.

예를 들어 [라이선스 소유자](#account-ownership-and-licenses)만 [!DNL Commerce] 서비스를 SaaS 데이터 공간에 연결하는 데 필요한 [!DNL Commerce] 서비스 API 키를 생성할 수 있습니다. 기본적으로 각 프로젝트에는 한 개의 프로덕션 데이터와 두 개의 테스트 데이터 공간이 포함됩니다. 공유 사용자는 라이선스 소유자를 대신하여 키를 생성할 수 없습니다. 라이선스 소유자는 필요에 따라 개발 팀과 키를 공유할 수 있습니다.

다음 스크린샷은 계정 대시보드를 보여 줍니다.

![내 [!DNL Commerce] 계정](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>[!DNL Commerce] 계정은 현재 청구 기록에 대한 액세스를 더 이상 제공하지 않습니다. [!UICONTROL Billing History] 섹션에는 Adobe이 청구를 별도의 시스템으로 이동하기 전에 생성된 이전 송장만 표시됩니다. 2024년 12월 이후 발행된 송장은 CSM(Customer Success Manager)에게 문의하십시오. [!DNL Commerce] 계정 페이지에서 이러한 송장을 사용할 수 없습니다.

[!DNL Commerce] 계정 로그인은 저장소 관리자 로그인과 별개입니다. 일반적으로 각각에 대해 서로 다른 자격 증명을 사용하며 각 시스템에 대한 액세스는 독립적으로 관리됩니다. Adobe ID을 사용하여 저장소 관리자도 로그인하려면 [!DNL Commerce]*에 대한* IMS 통합 안내서에서 [Adobe ID과(와)  [!DNL Commerce] 관리자 통합 구성](/help/getting-started/adobe-ims-config.md)을(를) 참조하십시오.

## [!DNL Commerce] 계정 만들기 {#create-a-commerce-account}

누구나 무료 [!DNL Commerce] 계정을 만들 수 있습니다. 사용하는 전자 메일 주소는 하나의 [!DNL Commerce] 계정에만 연결할 수 있습니다.

>[!NOTE]
>
>Adobe ID을 사용하여 [!DNL Commerce] 계정을 만들고 액세스하십시오.
>
>새 라이선스 소유자 또는 2022년 8월 이후 로그인하지 않은 기존 계정 소유자인 경우 MAGE ID와 동일한 이메일 주소를 사용하여 Adobe ID을 만들거나 로그인해야 합니다. [공유 액세스](#providing-shared-access-to-your-commerce-account)를 부여하거나 [!DNL Commerce] 서비스 API 키를 생성하려면 먼저 Adobe ID을 MAGE ID에 연결해야 합니다. [계정에 로그인 [!DNL Commerce] 계정](#sign-in-to-your-commerce-account)을 참조하세요.

1. [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login/)&#x200B;(으)로 이동합니다.

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;을(를) 클릭합니다.

1. Adobe ID이 없으면 **[!UICONTROL Create an account]**&#x200B;을(를) 클릭합니다. 그렇지 않으면 마지막 단계로 건너뜁니다.

   ![계정 링크 만들기](./assets/account-create-link.png){width="700"}

1. 등록 양식을 작성하십시오.

   ![계정 정보](./assets/account-create.png){width="700"}

1. **[!UICONTROL Create account]**&#x200B;을(를) 클릭합니다.

1. 전자 메일 주소로 전송된 인증 코드를 입력합니다.

   ![확인 코드 입력](./assets/verification-code.png){width="700"}

1. Adobe ID이 만들어지고 확인되면 [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)&#x200B;(으)로 돌아갑니다.

   MAGE ID가 생성되고 Adobe ID에 자동으로 연결됩니다.

>[!NOTE]
>
>계정을 만든 후에는 Adobe에서 [Adobe ID에 대한 2단계 인증을 설정하는 것이 좋습니다](https://helpx.adobe.com/kr/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html).

## [!DNL Commerce] 계정에 로그인 {#sign-in-to-your-commerce-account}

[!DNL Commerce] 계정에 액세스하려면 Adobe ID이 필요합니다. 다음 그룹 중 하나에 해당되는 경우 MAGEID와 동일한 이메일 주소를 사용하여 Adobe ID을 연결해야 합니다.
- **새 라이선스 소유자**: Commerce 라이선스가 최근에 MAGEID로 프로비저닝되었으며 아직 Adobe ID에 연결하지 않았습니다.
- **기존 계정 보유자**: 이전 MAGEID 계정이 있으며 2022년 8월 이후 로그인하지 않았습니다.

1. [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login/)&#x200B;(으)로 이동합니다.

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;을(를) 클릭합니다.

   ![Adobe 로그인으로 로그인 화면](./assets/sign-in-with-adobe.png){width="700"}

1. 전자 메일 주소를 입력하고 **[!UICONTROL Continue]**&#x200B;을(를) 클릭합니다.

1. 로그인을 완료하려면 나타나는 메시지를 따릅니다.

   [!DNL Commerce] 계정 대시보드가 열립니다.

## 암호 재설정

Adobe ID의 암호를 재설정합니다.

1. [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login/)&#x200B;(으)로 이동합니다.

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;을(를) 클릭합니다.

1. **[!UICONTROL Get help signing in]**&#x200B;을(를) 클릭합니다.

   ![도움말 로그인](./assets/sign-in-get-help.png){width="700"}

1. **[!UICONTROL Reset your password]**&#x200B;을(를) 클릭합니다.

   ![암호 변경](./assets/change-password.png){width="700"}

1. 이메일 주소를 입력합니다.

1. **[!UICONTROL Continue]**&#x200B;을(를) 클릭합니다.

   재설정을 완료하려면 프롬프트의 안내를 따릅니다.

## Adobe ID 및 MAGE ID 시나리오 {#adobe-id-and-mage-id-scenarios}

Magento 계정이라고도 하는 클래식 [!DNL Commerce] 계정은 MAGE ID와 해당 권한을 보유하고 있는 계정입니다. [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)에서 관리하고 MAGE ID에 연결된 Adobe ID으로 로그인합니다. 클라우드 프로젝트 액세스와는 별개입니다.

다음 표는 각 상황에서 Adobe ID과 MAGE ID를 사용하여 수행할 작업과 이후 예상되는 작업을 보여 줍니다.

| 시나리오 | 진행 상황 | Adobe ID으로 수행할 작업 | MAGE ID / [!DNL Commerce] 계정에 대해 수행할 작업 | 결과 |
| --- | --- | --- | --- | --- |
| Adobe 및 [!DNL Commerce]을(를) 처음 사용함 | Adobe ID 없음, 이미지 ID 없음 | [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)에 로그인하는 동안 메시지가 표시되면 Adobe ID을 만듭니다. | Adobe ID이 만들어지면 다시 로그인합니다. | [!DNL Commerce] 계정이 만들어지고 MAGE ID가 생성되어 Adobe ID에 연결됩니다 |
| Adobe ID이 있지만 아직 MAGE ID가 없음 | 다른 Adobe 제품만 사용하거나 [!DNL Commerce] 계정 로그인 페이지에서 로그인한 적이 없습니다. | Adobe ID을 사용하여 [Adobe Commerce 계정](https://account.magento.com/customer/account/login)에 로그인합니다. | 로그인에 성공하면 [!DNL Commerce] 계정 및 MAGE ID가 만들어집니다. | MAGE ID가 자동으로 생성되고 연결됩니다. |
| 이전 MAGE ID를 가진 이전 [!DNL Commerce] 고객 | 기존 MAGE ID는 있지만 Adobe ID은 없음 | 기존 MAGE ID와 동일한 이메일을 사용하여 <https://account.adobe.com>에서 Adobe ID 만들기 | **[!UICONTROL Sign in with Adobe ID]**&#x200B;을(를) 사용하여 [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)에 로그인 | 기존 MAGE ID가 새 Adobe ID에 연결됨 |
| 새 소유자 또는 이메일 주소로 계정 전송 | 올바른 경로는 현재 소유자 및 새 소유자에게 이미 Adobe ID 및 MAGE ID가 있는지 여부에 따라 다릅니다 | [Adobe Commerce 계정 전송](commerce-account-transfer.md)에서 전송 유형을 식별합니다. 일부 전송 경로는 임시 이메일 주소를 사용합니다. | Adobe ID 이메일 변경이 완료되면 새 소유자가 지원 요청을 제출하여 지원에서 계정 레코드를 업데이트할 수 있습니다. | 새 소유자에게 [!DNL Commerce] 계정이 있습니다. 클라우드 프로젝트 소유권은 변경되지 않습니다. |
| 클라우드 프로젝트 로그인만 사용(accounts.magento.cloud) | 클라우드 프로젝트에 액세스할 수 있지만 클래식 [!DNL Commerce] 계정은 액세스할 수 없습니다. | 클라우드 프로젝트용 Adobe ID을 계속 사용 | 마켓플레이스/라이선스가 필요한 경우 동일한 Adobe ID을 사용하여 [[!DNL Commerce] 계정 로그인 페이지](https://account.magento.com/customer/account/login)에도 로그인하십시오. | 클래식 [!DNL Commerce] 계정 및 MAGE ID가 만들어지고 Adobe ID에 연결됩니다. 클라우드 프로젝트 액세스는 별도로 유지됩니다. Accounts.magento.cloud 및 Magento.com 로그인을 연결하려면 [Magento.com 연결 및 accounts.magento.cloud 계정 로그인](https://experienceleague.adobe.com/ko/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins)을 참조하십시오. |
| 새로 프로비저닝된 MAGEID가 있는 새 라이선스 소유자 | 전자 메일 주소에 대한 새 [!DNL Commerce] 라이선스 및 MAGEID가 만들어졌지만 아직 Adobe ID에 로그인하거나 연결하지 않았습니다. | **[!UICONTROL Sign in with Adobe ID]**&#x200B;을(를) 사용하여 [Commerce 계정 로그인 페이지](https://account.magento.com)에 로그인합니다. | 라이선스의 이메일 주소와 일치하는 이메일 주소를 입력하거나 동일한 이메일 주소를 사용하여 account.adobe.com에서 새 Adobe ID을 만듭니다. | Adobe ID이 새로 제공된 MAGEID에 연결되어 [!DNL Commerce] 계정 권한을 잠금 해제하고 공유 액세스 권한을 부여할 수 있습니다. |

[!DNL Commerce] 권한이 필요한데 MAGE ID가 없는 경우 해당 권한과 연결된 전자 메일 주소를 사용하는 Adobe ID으로 [[!DNL Commerce] account](https://account.magento.com/customer/account/login)에 로그인하십시오. MAGE ID 또는 권한이 여전히 표시되지 않으면 지원 센터 또는 계정 소유자에게 문의하십시오.

## 계정 소유권 및 라이선스 {#account-ownership-and-licenses}

계정 소유권과 [!DNL Commerce] 라이선스는 계정을 사용하여 수행할 수 있는 작업과 지원 권한을 사용할 수 있는지 여부를 결정합니다.

라이선스 소유자라고도 하는 계정 소유자는 클래식 Commerce 계정 및 해당 라이선스와 관련된 비즈니스 책임을 관리합니다. 계정 소유자는 공유 액세스 권한을 부여할 수 있습니다.

[!DNL Commerce] 조직은 [!DNL Commerce] 계정 및 지원 권한과 연결된 Adobe Experience League 지원 엔터티입니다. [!DNL Commerce]개의 지원 사례를 제출하거나 관리할 때 조직을 선택하십시오.

- 계정 소유자가 아닌 경우 먼저 [계정을 만든 다음 [!DNL Commerce] 계정](#create-a-commerce-account)을(를) 계정 소유자에게 [공유 액세스 권한](#providing-shared-access-to-your-commerce-account)을 부여하도록 요청하여 계정에 대한 액세스 권한을 제한합니다.
- 계정 소유자가 2022년 8월 이후 로그인하지 않은 경우 MAGE ID와 동일한 이메일 주소로 Adobe ID을 만들어야 합니다. 공유 액세스 권한을 부여하려면 먼저 Adobe ID을 MAGE ID에 연결해야 합니다. [계정에 로그인 [!DNL Commerce] 계정](#sign-in-to-your-commerce-account)을 참조하세요.
- 계정 소유자가 회사를 떠났거나, 더 이상 계정에 액세스할 수 없거나, 계정을 다른 전자 메일 주소로 전송해야 하는 경우 [계정 전송 프로세스](commerce-account-transfer.md)를 사용하여 소유권을 새 연락처 또는 전자 메일 주소로 이동합니다.
- [지원 사례](https://experienceleague.adobe.com/ko/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)을(를) 제출할 때 [!DNL Commerce] 조직을 찾을 수 없는 경우 다음을 확인하십시오.
  - 올바른 조직을 선택했는지 확인합니다.
  - 계정에 필요한 지원 권한이 있는지 확인합니다.
  - 둘 다 올바른 경우 지원 센터 또는 계정 소유자에게 연락하여 계정과 조직 간의 연관성을 조사하십시오.
- 라이센스가 만료된 경우 라이센스를 갱신할 때까지 지원 권한을 사용할 수 없습니다.
- 라이센스가 새 계약에 따라 재예약되거나 다른 조직으로 전송되는 경우 새 라이센스 소유자는 자신의 Adobe ID을 새 라이센스와 연결된 MAGE ID에 연결하고 공유 액세스 권한을 다시 부여해야 합니다. 이전 MAGE ID의 공유 액세스는 자동으로 이전되지 않습니다.

  다시 예약하여 새 [!DNL Commerce] 조직도 만든 경우 이전 조직에서 더 이상 새 사례를 허용하지 않으므로 사용자는 새 조직에 지원 사례를 제출해야 합니다.

## [!DNL Commerce] 계정에 대한 액세스 공유 {#providing-shared-access-to-your-commerce-account}

계정 소유자는 신뢰할 수 있는 직원 및 서비스 공급자에게 공유 액세스 권한을 부여하여 지원 사례 열기 및 추적을 포함한 지원 및 계정 관련 기능을 사용할 수 있습니다. 공유 액세스는 [!DNL Commerce] 계정에 대한 제한된 액세스를 제공합니다. 소유권을 이전하거나 Cloud Console 프로젝트 액세스 권한을 부여하지 않습니다.

- 계정 소유자가 아닌 경우 계정 소유자에게 공유 액세스 권한을 부여하기 전에 [계정을 만듭니다 [!DNL Commerce] 계정](#create-a-commerce-account).

- 계정 소유자가 회사를 떠났거나 더 이상 계정에 액세스할 수 없는 경우 [계정 양도 프로세스](commerce-account-transfer.md)를 사용하여 소유권을 새 연락처로 이동하세요. 계정 소유자는 공유 액세스를 구성합니다. 지원에서 구성되지 않습니다.

>[!NOTE]
>
>공유 사용자는 다른 사용자에게 공유 액세스 권한을 부여하거나 전송할 수 없습니다.

자세한 단계는 [계정 공유 [!DNL Commerce] 를 참조하십시오](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [계정 공유 [!DNL Commerce] 계정](commerce-account-share.md)—신뢰할 수 있는 사용자에게 제한된 액세스 권한 부여
>- [Adobe Commerce 계정 양도](commerce-account-transfer.md)—새 연락처 또는 전자 메일 주소로 소유권 이동
>- [계정 보안 [!DNL Commerce] 계정](commerce-account-secure.md)—이중 인증 사용
>- [Adobe Commerce용 Experience League 지원 사용 안내서](https://experienceleague.adobe.com/ko/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)—지원 사례를 제출하고 관리합니다.
