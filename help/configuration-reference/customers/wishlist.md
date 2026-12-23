---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Commerce 관리자의 [!UICONTROL Customers] > [!UICONTROL Wish List] 페이지에서 구성 설정을 검토합니다.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>위시리스트를 통해 등록된 고객은 향후 구매할 제품 컬렉션을 직접 만들 수 있습니다. 고객 간 위시리스트를 공유할 수 있습니다.

## [!UICONTROL General Options]

![일반 옵션](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 필드 | [범위](../../getting-started/websites-stores-views.md#scope-settings) | 설명 |
|--- |--- |--- |
| [!UICONTROL Enabled] | 스토어 뷰 | 스토어에 대한 위시리스트 모듈을 활성화합니다. 옵션: `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | 스토어 뷰 | 사이드바에서 위시리스트의 가시성을 지정합니다. <br/>옵션: `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | 웹 사이트 | ![Adobe Commerce](../../assets/adobe-logo.svg)(Adobe Commerce as a Cloud Service만 해당) 구매자가 재고 부족 제품을 희망 목록에 추가할 수 있는지 여부를 결정합니다. 이 설정은 위시리스트 동작에만 영향을 줍니다. 카탈로그 가시성이나 제품 판매성은 변경되지 않습니다. 옵션: `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | 스토어 뷰 | ![Adobe Commerce](../../assets/adobe-logo.svg)(Adobe Commerce만 해당) `Yes`(으)로 설정하면 고객이 여러 위시리스트를 만들고 유지 관리할 수 있습니다. 옵션: `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | 스토어 뷰 | ![Adobe Commerce](../../assets/adobe-logo.svg)(Adobe Commerce만 해당) 여러 개의 위시리스트를 사용하는 경우 은 고객이 계정과 연결할 수 있는 최대 위시리스트 수를 결정합니다. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![공유 옵션](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 필드 | [범위](../../getting-started/websites-stores-views.md#scope-settings) | 설명 |
|--- |--- |--- |
| [!UICONTROL Email Sender] | 스토어 뷰 | 위시리스트가 공유될 때 보낸 메시지의 발신자로 표시되는 스토어 연락처를 결정합니다. 기본 연락처: `General Contact` |
| [!UICONTROL Email Template] | 스토어 뷰 | 위시리스트가 공유될 때 보내는 메시지에 사용할 이메일 템플릿을 결정합니다. 기본 템플릿: `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | 스토어 뷰 | 일괄 처리할 수 있는 최대 이메일 수를 결정합니다. 최대 한도를 설정하면 서버의 부하를 줄이는 데 도움이 될 수 있습니다. 허용되는 최대 수는 10,000입니다. 기본값: `10` |
| [!UICONTROL Email Text Length Limit] | 스토어 뷰 | 메시지에 포함할 수 있는 최대 문자 수를 결정합니다. 허용되는 최대 수는 10,000입니다. 기본값: `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![내 위시리스트 링크](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| 필드 | [범위](../../getting-started/websites-stores-views.md#scope-settings) | 설명 |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | 웹 사이트 | 고객 계정 대시보드의 위시리스트 요약 표시를 구성합니다. 옵션: `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
