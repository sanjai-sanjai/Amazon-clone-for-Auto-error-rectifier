<p align="center">
  <img src="docs/images/banner.png" alt="Amazon Clone: a storefront web page and a Flutter shopping app" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
</p>

This repository holds two separate Amazon-style shopping projects, built for learning:

| Project | What it is | Built with |
| --- | --- | --- |
| [`amazon-clone`](amazon-clone) | A front-end copy of the Amazon.in homepage | HTML, CSS, JavaScript |
| [`flutterzon_bloc`](flutterzon_bloc) | A full shopping app with accounts, cart, orders and an admin panel | Flutter, Bloc, Node.js, Express, MongoDB |

The two do not share code, so you can run either one on its own.

**Contents:** [Web storefront](#web-storefront) · [Flutter app](#flutter-app) · [Architecture](#architecture) · [Getting started](#getting-started) · [API](#api-overview) · [Project structure](#project-structure) · [Credits](#credits-and-license)

## Web storefront

<p align="center">
  <img src="docs/images/web-demo.gif" alt="Demo of the banner slider, the sidebar menu and the deals carousel" width="720">
</p>

- Hero banner that advances every two seconds, with previous and next buttons
- Slide-out category menu
- Product category cards
- "Today's Deals" carousel, filled from the data in `todayDeal.js`

It is a homepage only: search, sign-in and cart are visual, and the layout is designed for desktop screens.

| Sidebar menu | Today's Deals |
| --- | --- |
| ![Sidebar menu open over the homepage](docs/images/web-sidebar.jpg) | ![Today's Deals carousel](docs/images/web-deals.jpg) |

## Flutter app

![Flutterzon home, account, cart and menu screens](docs/images/app-home.jpg)

**For shoppers**

- Email and password accounts, with sign-in remembered between launches
- Browse by category, search, and a deal of the day
- Product ratings and recommendations
- Cart, save for later, wish list and browsing history
- Checkout with Google Pay in test mode, then order history and tracking

**For admins**

- Add and delete products and home-screen offers
- View orders and update their status
- See total earnings and earnings by category

<details>
<summary><b>More app screenshots</b></summary>

#### Products
![Deal of the day, category, details, search and rating screens](docs/images/app-product.jpg)

#### Cart and checkout
![Recommendations, saved items, cart and payment screens](docs/images/app-cart.jpg)

#### Orders and wish list
![Browsing history, order details, orders, search and wish list screens](docs/images/app-orders.jpg)

#### Admin
![Admin offers, categories, analytics and orders screens](docs/images/app-admin-dashboard.jpg)
![Admin add product, add offer and order status screens](docs/images/app-admin-manage.jpg)

</details>

## Architecture

How the Flutter app and its server fit together:

```mermaid
flowchart LR
    subgraph app["Flutter app"]
        UI["Screens and widgets"] <--> BLOC["Blocs and Cubits"]
        BLOC <--> REPO["Repositories"]
        REPO <--> CLIENT["API clients"]
    end
    subgraph server["Node.js server"]
        ROUTES["Express routes"] --> AUTH["JWT middleware"]
        AUTH --> MODELS["Mongoose models"]
    end
    CLIENT <-->|"HTTP + JSON"| ROUTES
    MODELS <--> DB[("MongoDB")]
    REPO -->|"Admin image uploads"| CLOUD["Cloudinary"]
```

## Getting started

```bash
git clone https://github.com/sanjai-sanjai/Amazon-clone-for-Auto-error-rectifier.git
cd Amazon-clone-for-Auto-error-rectifier
```

### Run the web storefront

The page uses JavaScript modules, so open it through a local server rather than by double-clicking the file:

```bash
cd amazon-clone
python -m http.server 5500
```

Then visit <http://localhost:5500>. You need an internet connection, because the images and icons load from the web.

### Run the Flutter app

You need Flutter (with Dart 3.1.5 or later), Node.js, a MongoDB Atlas cluster, and a Cloudinary account with an unsigned upload preset.

1. Create `flutterzon_bloc/config.env`. Git ignores this file.

   ```env
   PORT=3000
   DB_USERNAME=your_db_user
   DB_PASSWORD=your_db_password
   URI=http://YOUR_COMPUTER_IP:3000
   CLOUDINARY_CLOUDNAME=your_cloud_name
   CLOUDINARY_UPLOADPRESET=your_unsigned_preset
   ```

2. In `flutterzon_bloc/server/index.js`, change the host in the `DB` connection string (`cluster0.fkliyeh.mongodb.net`) to your own cluster's host.

3. Start the server:

   ```bash
   cd flutterzon_bloc/server
   npm install
   npm run dev
   ```

4. In a second terminal, from the repository root, start the app:

   ```bash
   cd flutterzon_bloc
   flutter pub get
   flutter run
   ```

New accounts are regular users. To open the admin panel, set that user's `type` field to `admin` in MongoDB.

> [!WARNING]
> This setup is for local learning only. The JWT signing key is hardcoded in the server, and `config.env`, including the database password, is bundled into the built app. Fix both before you deploy the server or share a build.

## API overview

Apart from sign-up, sign-in and the token check, requests need the sign-in token in an `x-auth-token` header. `/admin` routes also need an admin account.

| Area | Example endpoints |
| --- | --- |
| Accounts | `POST /api/signup`, `POST /api/signin` |
| Products | `GET /api/products?category=`, `GET /api/products/search/:name`, `GET /api/deal-of-the-day` |
| Cart | `GET /api/get-cart`, `POST /api/add-to-cart`, `POST /api/save-for-later` |
| Wish list | `GET /api/get-wish-list`, `POST /api/add-to-wish-list` |
| Orders | `POST /api/order`, `GET /api/orders/me` |
| Admin | `POST /admin/add-product`, `POST /admin/change-order-status`, `GET /admin/analytics` |

All routes are in [`flutterzon_bloc/server/routes`](flutterzon_bloc/server/routes).

## Project structure

```text
.
├── amazon-clone/            Web storefront
│   ├── index.html
│   ├── style.css
│   ├── javascript.js        Slider, sidebar and deals carousel
│   └── todayDeal.js         Deals data
├── flutterzon_bloc/         Flutter app
│   ├── lib/src/
│   │   ├── config/          Routes and theme
│   │   ├── data/            API clients, models, repositories
│   │   ├── logic/blocs/     State management
│   │   ├── presentation/    Screens and widgets
│   │   └── utils/           Constants and helpers
│   └── server/              Express API and MongoDB models
└── docs/images/             README images
```

## Credits and license

- `flutterzon_bloc` is [Flutterzon](https://github.com/tejasbadone/flutterzon_bloc) by **Tejas Badone**, used under the [MIT License](flutterzon_bloc/LICENSE). The app screenshots here come from that project.
- `amazon-clone` does not currently include a license.

This is an educational project and is not affiliated with or endorsed by Amazon. Amazon names, logos and product images belong to their respective owners.
