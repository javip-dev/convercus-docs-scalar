# Introduction to Key Concepts

Understanding the Convercus platform starts with a clear view of its key concepts. These concepts form the foundation of the loyalty ecosystem, defining how customer data, transactions, and promotions are structured and connected. This page introduces each concept at a high level, supported by the data model diagram, and links you to detailed subpages for deeper exploration.

***

## High-level overview

The Convercus data model connects multiple entities to create a seamless loyalty experience. At the center is the **Account**, which represents a customer’s loyalty profile. Accounts are enriched by **User data** and connected to **Memberships**. **Transactions** and **Bookings** record loyalty activities, while **Coupons** and **Loyalty Points** serve as incentives and rewards. **Partners** and **Interaction Points** define where and how loyalty interactions occur.

Below is the high-level diagram of the data model, showing how the concepts interact:

```mermaid
erDiagram
    ACCOUNT ||--o{ MEMBERSHIP : registers
    MEMBERSHIP }|--|{ USER : contains
    ACCOUNT ||--o{ IDENTIFIER : uses
    ACCOUNT ||--o{ BOOKING : receives
    ACCOUNT |o..o{ TRANSACTION : receives
    BOOKING |o..|| TRANSACTION : triggered
    ACCOUNT ||--o{ ACCOUNTCOUPON : assigned
    ACCOUNTCOUPON ||--|| COUPON : contains
    ACCOUNT ||--o{ NEWSPOST : assigned

```

***

## Key concepts at a glance



<Cards columns={3}>
  <Card title="Accounts / Identifier" href="https://doc.convercus.io/docs/account" icon="fa-regular fa-house" target="_self">
    The **Account** is the central element of the loyalty system. It holds the points balance of a customer and serves as the anchor for all related data like coupons and newsposts. Each account has a unique **accountId**. In addition, it can have multiple other identifiers to better connect with external systems.
  </Card>

  <Card title="User / Customer" href="https://doc.convercus.io/docs/user" icon="fa-solid fa-user" target="blank">
    The **User** contains ALL personal data such as name, birthdate, and address. A user can be linked to an account via membership.
  </Card>

  <Card title="Membership" href="https://doc.convercus.io/docs/memberships" icon="fa-solid fa-arrows-left-right" target="_blank">
    The **Membership** links one or several Users to an Account. It is typically created during registration and also stores opt-in data. Without a membership, an account can remain anonymous.
  </Card>
</Cards>

<Cards columns={3}>
  <Card title="Partner" href="https://doc.convercus.io/docs/partner" icon="fa-solid fa-sitemap" target="blank">
    A **Partner** represents a business entity participating in the loyalty program, such as a retailer, brand or business unit. Partners may have multiple stores or interaction points. Our system ensures that each Partner can only access their own data, maintaining strict separation and security.
  </Card>

  <Card title="Stores" href="https://doc.convercus.io/docs/stores" icon="fa-solid fa-store" target="blank">
    **Stores** represent physical or digital outlets that belong to a Partner. They provide the structural link between Partners and Interaction Points and are an important element for program reporting, coupon eligibility, and customer-facing features like the Store Finder.
  </Card>

  <Card title="Interaction Point" href="https://doc.convercus.io/docs/interaction-points" icon="fa solid fa-cash-register" target="_blank">
    An **Interaction Point** represents the place where loyalty interactions occur, such as POS systems, online shops, or apps. They provide the context for transactions and bookings.
  </Card>
</Cards>

<Cards columns={3}>
  <Card title="Transactions" href="https://doc.convercus.io/update/docs/transactions" icon="fa-solid fa-cart-shopping" target="_blank">
    A **Transaction** represents a purchase or activity at a point of sale (POS) or webshop. Transactions generate **Bookings**, which in turn credit or debit loyalty points.
  </Card>

  <Card title="Loyalty Points" href="https://doc.convercus.io/docs/loyalty-points" icon="fa-solid fa-piggy-bank" target="_blank">
    **Loyalty Points** are the currency of the program. Customers earn them through transactions and can redeem them in exchange for rewards or discounts.
  </Card>

  <Card title="Coupons" href="https://doc.convercus.io/update/docs/coupons" icon="fa-solid fa-gifts" target="_blank">
    A **Coupon** provides additional incentives such as discounts, multipliers, or extra points. Accounts can be assigned to coupons individually or through campaigns.
  </Card>
</Cards>



***

## Managing key concepts

Each of these objects can be configured in the Convercus environment. For detailed steps on managing them, see the [Configuration Guide](https://doc.convercus.io/docs/configure-environment#/).

***

## Next steps

Click on any of the boxes above to dive into the dedicated subpages, where you will find detailed explanations, dependencies, database mappings, and API references for each key concept.
