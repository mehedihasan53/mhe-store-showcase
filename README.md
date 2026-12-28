# MHE Store | Bilingual e-commerce platform

[Mehedi Hasan Emon](https://github.com/mehedihasan53) · [Portfolio](https://mehedi-hasan-emon.vercel.app/) · [Case study](https://mehedi-hasan-emon.vercel.app/projects/mhe-store)

I built MHE Store around two customer choices. Shoppers can browse in Bangla or English and place an order without first creating an account.

![MHE Store — storefront in English with a featured product and category filters](https://raw.githubusercontent.com/mehedihasan53/portfolio_mehedi/4e9e7d5b0190d64f1a210e15dc622262a6eb29d5/public/images/projects/mhe-store-ui.jpg)

## Engineering notes

The Next.js storefront uses React for the shopping interface and Prisma with PostgreSQL for storage. The catalog, cart and order history serve different stages of one purchase. The checkout supports a guest path so a customer can order without registering.

**Review the flow** · Switch languages, add a product, check the quantity and total, then inspect the delivery form. The preview above uses the English storefront.

## Shopping flow

| Step | Customer action | What the store shows |
| --- | --- | --- |
| Browse | Search or choose a category | Product information and price |
| Cart | Review quantities | Selected items and order total |
| Checkout | Enter delivery details | Guest checkout and cash on delivery |
| Follow-up | Check the order | Its current status |

## Design decisions

- Keep the product catalog and checkout language consistent so customers can follow an order in their preferred language.
- Separate customer order tracking from staff controls for managing products and stock.
- Show the cart before collecting delivery information. A shopper can review the order before sharing personal details.

---

**Repository scope** · Public project overview. The application source code and operational data are private.
