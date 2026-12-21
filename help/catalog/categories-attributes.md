---
title: 범주 속성
description: 카탈로그에서 범주 속성을 만들고 관리합니다.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# 범주 속성

>[!NOTE]
>
>이 기능은 [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/ko/docs/commerce/aco-optimizer-connector/overview)을(를) 통해 Adobe Commerce과 통합된 **클라우드 또는 온-프레미스**&#x200B;에서 사용할 수 있습니다.

범주 속성은 카탈로그의 범주를 설명하는 데 사용되는 추가 필드입니다. 예를 들어 카테고리 자막 또는 요약에 대한 필드를 추가할 수 있습니다. 저장소 구성은 범주를 구성할 때 사용할 수 있는 특성을 정의합니다.

범주 속성을 다음 유형 중 하나로 정의할 수 있습니다.

* `Text Field` - 부제목과 같이 텍스트를 입력할 수 있는 한 줄 필드입니다.
* `Text Area` - 요약과 같이 더 긴 텍스트를 입력하기 위한 여러 줄 필드입니다.
* `Yes/No`—사전 정의된 `Yes` 및 `No` 값이 있는 선택 항목
* `Date`—이벤트가 발생하는 시기를 나타내는 날짜를 선택하거나 입력하기 위한 필드입니다.

## 범주 속성 관리

_[!UICONTROL Category Attributes]_&#x200B;페이지에 범주에 사용할 수 있는 특성이 표시됩니다.

![범주 특성 표](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

격자에는 다음 정보가 포함됩니다.

| 열 | 설명 |
|--- |--- |
| [!UICONTROL ID] | 속성에 할당된 고유 식별자. |
| [!UICONTROL Attribute Code] | 속성을 식별하는 데 사용되는 내부 이름입니다. |
| [!UICONTROL Default Label] | 속성을 식별하는 레이블입니다. |
| [!UICONTROL Data Type] | 속성에 포함된 정보의 유형입니다. |

{style="table-layout:auto"}

[필터 컨트롤](../getting-started/admin-grid-controls.md)을 사용하여 표에서 범주 특성을 찾습니다. 특성을 관리하려면 _[!UICONTROL Action]_&#x200B;열의&#x200B;**[!UICONTROL Select]**&#x200B;메뉴를 사용합니다.

## 범주 속성 만들기

1. _관리자_ 사이드바에서 **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**(으)로 이동합니다.

1. 오른쪽 상단에서 **[!UICONTROL Add New Attribute]**&#x200B;을(를) 클릭합니다.

   ![범주 특성 속성](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. **[!UICONTROL Default Label]**&#x200B;에 대해 특성을 식별하는 레이블을 입력하십시오.

1. 고유한 **[!UICONTROL Attribute Code]**&#x200B;을(를) 입력하십시오.

   속성 코드는 밑줄이 허용된 소문자와 숫자를 사용해야 합니다. 코드는 문자로 시작해야 하며 공백을 포함할 수 없습니다.

1. **[!UICONTROL Data Type]**&#x200B;을(를) 특성에 포함된 정보 유형으로 설정하십시오.

   | 데이터 유형 | 설명 |
   |--- |--- |
   | [!UICONTROL Text Field] | 텍스트를 입력하기 위한 한 줄 필드. |
   | [!UICONTROL Text Area] | 긴 텍스트를 입력하기 위한 여러 줄 필드입니다. |
   | [!UICONTROL Yes/No] | 사전 정의된 `Yes` 및 `No` 값이 있는 선택 사항입니다. |
   | [!UICONTROL Date] | 날짜를 선택하거나 입력하기 위한 필드입니다. |

   {style="table-layout:auto"}

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.
