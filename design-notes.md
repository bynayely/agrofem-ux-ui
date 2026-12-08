# AgroFem design notes

[Back to the case study](README.md)

## Role and attribution

As **UX/UI Designer & Requirements Analyst**, Nayely gathered and analyzed client requirements, identified user needs and business processes, defined modules and functionality, and designed the information architecture and user flows. Her work covered desktop and mobile interfaces, roles and permissions, and workflows for sales, inventory, invoicing, cash management and reporting. She also designed UI components and prototypes.

The screen index, portfolio exports, Figma page structure, native library migration and handoff review were prepared later.

## Screen index

The Figma file contains 13 desktop frames at 1,280 px and nine mobile frames at 390 px. The desktop index includes portfolio exports. Both indexes link to the editable frames.

### Desktop

| Area | Interface and state | Figma |
| --- | --- | --- |
| Access | [Sign in](assets/screens/sign-in.png) - Username or email, password, remember me and recovery entry. | [Iniciar sesión](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1228) |
| Overview | [Home](assets/screens/home.png) - Daily sales, current cash, low-stock summary and a short attention list. | [Inicio](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-2) |
| Point of sale | [Ready to scan](assets/screens/sales-ready.png) - Barcode or name search, an empty basket, the last-sale summary and keyboard shortcut hints. | [Ventas](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-425) |
| Point of sale | [Sale in progress](assets/screens/checkout.png) - Product list, quantity controls, discount, customer, payment method, amount received and change. | [Venta en curso](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1012) |
| Point of sale | [Sale completed](assets/screens/sale-complete.png) - Receipt summary, invoice detail and print actions, and a new sale action. | [Venta completada](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1655) |
| Point of sale | [Unrecognized product](assets/screens/unknown-product.png) - Barcode lookup exception with cancel and register-product actions. | [Producto no registrado](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-789) |
| Inventory | [Stock list](assets/screens/inventory.png) - Search, status and category filters, stock, presentation, price and a low-stock alert. | [Inventario](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-136) |
| Inventory | [Add a product](assets/screens/add-product.png) - Identification, category, unit of sale, pricing, opening stock, alert threshold and an option for lot or expiry tracking. | [Agregar producto](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-612) |
| Cash operations | [Open drawer](assets/screens/cash.png) - Opening balance, shift sales, expected cash, payment breakdown and recent movements. | [Caja](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1299) |
| Cash operations | [Record a withdrawal](assets/screens/cash-withdrawal.png) - Amount, reason, optional note and projected cash after the withdrawal. | [Registrar salida](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1940) |
| Cash operations | [Close the drawer](assets/screens/cash-close.png) - Expected cash, counted cash, difference, optional shift notes and a matched-cash state. | [Cerrar caja](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1787) |
| Reporting | [Sales reports](assets/screens/reports.png) - Date ranges, customer or invoice search, category filter, totals and printing. | [Reportes](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-2073) |
| Administration | [Settings](assets/screens/settings.png) - Entry points for business data, roles and permissions, payment methods, categories, units and receipt printing. | [Configuración](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=1-1494) |

### Mobile

| Area | Interface and state |
| --- | --- |
| Access | [Sign in](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-559) - Credentials and account recovery entry. |
| Overview | [Home](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-612) - Daily sales, drawer status and low stock. |
| Sales | [Sales history](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-2) - Invoice search and date filters. |
| Sales | [Invoice detail](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-134) - Items, totals, payment and receipt action. |
| Inventory | [Product list](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-427) - Search, stock filters and product details. |
| Inventory | [Product detail](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-219) - Availability, prices, lots and expiry dates. |
| Cash operations | [Shift summary](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-305) - Expected cash and recent movements. |
| Reporting | [Sales reports](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-702) - Invoice history, categories and date ranges. |
| Navigation | [More menu](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=5-849) - Reports, settings, profile and sign-out entries. |

## Interface foundations

The following values were sampled from the frames.

| Role | Values observed |
| --- | --- |
| Main actions and active navigation | `#D22C12` action fill with white text, and `#D22C12` on `#FFEEEB` in the active home navigation item |
| Surfaces | `#FFFFFF` cards, `#F7F7F5` home and inventory backgrounds, `#FCF9F8` on sales and cash screens |
| Text | `#202020` for prominent text and `#666666` for secondary labels |
| Available | `#047857` text on `#ECFDF5` |
| Low stock | `#B45309` text on `#FFFBEB` in the inventory list |
| Out of stock | `#BE123C` text on `#FFF1F2` |

Work Sans appears in Regular, Medium, SemiBold and Bold. The home title uses 30 px Bold, its primary action uses 16 px SemiBold, and inventory status labels use 12 px Medium. Corners of 8 px and 12 px recur across the frames, alongside fully rounded status pills.

The four native variable collections are Primitive Colors, Semantic Colors, Spacing, and Sizing & Radius. The file includes 19 component sets and native text and effect styles. The product registration form, cash withdrawal form and inventory pagination retain editable layers where instance substitution changed the rendered comparison. [Explore the component library](https://www.figma.com/design/CewnVbj9PtECuUXdhvRgdV/Agrofem-UX-UI-Design?node-id=6-3287)

## Evidence and open questions

- The later handoff review verified 125 prototype connections and eight named starting points. It also included functional checks of checkout and mobile product lookup in Figma presentation mode. Save, withdrawal and closeout confirmation, printing, password recovery, profile and detailed settings still need additional screens or behavior.
- Sales, inventory and cash figures appear as interface examples. The file provides no basis for claims about user research, implementation, adoption or measured outcomes.
