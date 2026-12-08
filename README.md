# AgroFem

![AgroFem case study cover showing the desktop dashboard, with a daily summary for sales, cash and low stock](assets/cover.png)

**Desktop and mobile UX/UI case study - Food distribution and business operations**

AgroFem brings sales, stock and cash management into one Spanish-language workspace for a food distributor in the Dominican Republic. The design follows work at the counter and at the end of a shift, from finding a product to reconciling cash.

**My role - UX/UI Designer & Requirements Analyst**

[View the Figma design](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=12-2) - [Browse all 22 screens](design-notes.md#screen-index)

## Context and design goals

Counter staff need to find and charge for products while keeping the current sale in view. Staff overseeing a shift need to see what requires attention and compare the cash in the drawer with what the system expects. The interface addresses both tasks through a dedicated point of sale and a dashboard that puts daily sales, the open drawer and low stock at the top.

- Make product entry work for barcode scanning and manual search.
- Keep quantities, payment method, total and change visible during checkout.
- Surface stock and cash exceptions where staff can act on them.

## Users and scope

| Role represented in the design | Tasks the interface supports |
| --- | --- |
| Cashier | Find items, adjust quantities, collect payment, review change and print an invoice. |
| Administrator | Monitor stock, register products, review sales reports, reconcile the drawer and manage system settings. |

The desktop workspace supports checkout, product registration and cash reconciliation. The mobile workspace focuses on looking up sales, invoices, products and lots, and checking the status of the cash drawer.

## My responsibilities

- Gathered and analyzed client requirements, identified user needs and business processes, and defined the system modules and functionality.
- Designed the information architecture and user flows, including how roles and permissions shape what each user can see and do.
- Designed desktop and mobile interfaces for sales, inventory, invoicing, cash management and reporting.
- Designed UI components and prototypes for those workflows.

## Design decisions

- **Prioritize the shift overview.** Home uses three summary cards and a short stock-attention list, with a direct action to start a sale.
- **Separate product entry from settlement.** Checkout puts item quantities and actions on the left, with totals and payment controls beside them.
- **Show the effect of cash actions.** A withdrawal previews the new expected balance. Closing compares expected and counted cash in the same view.

## User flows

The Figma prototype has eight starting points across desktop and mobile. During the later handoff review, the desktop checkout and mobile inventory journeys were checked in Figma presentation mode. [Explore the flows and handoff notes](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=18-1666)

### Ring up a sale

[![Three desktop screens showing the point of sale ready for a scan, checkout with items, and a completed sale](assets/point-of-sale.png)](assets/point-of-sale.png)

Scan or search for a product → review quantities and choose a payment method → charge and review the invoice confirmation. The cash example also shows the received amount and change. An [unrecognized barcode](assets/screens/unknown-product.png) opens a modal with options to cancel or register the product.

### Manage products and stock

[![Inventory list with stock-state labels next to the form for adding a product](assets/inventory.png)](assets/inventory.png)

Open Inventory → search or filter by status or category → review stock. The **Add product** action opens a form for product details, unit, price, opening quantity and the minimum quantity that triggers a replenishment alert.

### Reconcile the drawer

[![Cash register summary next to the closeout screen showing expected cash, counted cash and their difference](assets/cash.png)](assets/cash.png)

Review the shift summary → open the closeout form → compare the expected cash with the counted amount. A separate [withdrawal form](assets/screens/cash-withdrawal.png) shows the expected balance before and after the withdrawal. Confirmation outcomes still need destination screens.

### Look up a product on mobile

Open Inventory → choose **Ver detalle** on the first product → review stock, prices and lot expiry dates → return to Inventory. [Try the mobile inventory prototype](https://www.figma.com/proto/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?page-id=6%3A3284&node-id=5-427&starting-point-node-id=5%3A427)

## Design system

[![AgroFem interface foundations showing red-orange actions, warm neutral surfaces, stock status colors and Work Sans](assets/foundations.png)](assets/foundations.png)

Work Sans supports dense tables, compact controls and prominent totals. Red-orange marks primary actions and active navigation. Stock labels pair color with explicit text, including **Disponible**, **Inventario bajo** and **Agotado**. Repeated patterns include the sidebar, summary cards, labeled forms, status pills and data tables. [View palette values and component notes](design-notes.md#interface-foundations)

## Portfolio documentation and Figma handoff

After the original design work, the screens were organized into seven Figma pages and documented for portfolio review and development handoff. The reorganized file links four variable collections and native text and effect styles to the existing screens. It contains 87 main components and 80 verified instances. The 22 original editable frames are preserved in the Archive page.

## Final interfaces

The [screen index](design-notes.md#screen-index) covers 13 desktop screens and nine mobile screens. Desktop exports retain the Spanish interface copy and mask identifiers. The mobile entries link directly to their editable Figma frames.

## Learnings and opportunities

Putting the expected balance beside the counted amount gives the user a concrete check before confirming a close. The same principle is visible in checkout, where the amount due, payment method and change stay together.

- Align the barcode in the scanner field with the code displayed in the unrecognized-product modal, then define what happens to the current sale if the user registers the item.
- Reconcile the checkout layouts across idle, unrecognized-product and active-sale states so core controls stay in predictable locations.
- Use consistent sample data across the checkout and receipt and across the mobile stock list and product detail.
- Prototype a cash mismatch and confirm how the interface communicates the difference and handles a close with a discrepancy.

[View the Figma design](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=12-2) - [GitHub profile](https://github.com/bynayely)
