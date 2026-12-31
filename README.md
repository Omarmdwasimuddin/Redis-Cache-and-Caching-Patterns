# NestJS + Nx-এ Redis Caching (Cache-Aside ও Write-Through)

বারবার database-এ না গিয়ে জনপ্রিয় data **Redis**-এ রেখে দ্রুত ফেরত দেওয়াই caching।

---

## ১. দুটি pattern

### Cache-Aside (পড়ার সময়)

```text
Request ──> Redis-এ আছে? ── হ্যাঁ ──> ফেরত দাও        (Cache Hit)
                 │
                 └── না ──> Database থেকে আনো ──> Redis-এ রাখো ──> ফেরত দাও   (Cache Miss)
```

### Write-Through (লেখার সময়)

```text
Update ──> Database update ──> Redis-ও সাথে সাথে update
```

| শব্দ | সহজ অর্থ |
|---|---|
| **Cache Hit** | data cache-এ পাওয়া গেছে |
| **Cache Miss** | cache-এ নেই, database থেকে আনতে হবে |
| **TTL** | কতক্ষণ পর cache নিজে থেকে মুছে যাবে |

---

## ২. WSL Ubuntu-তে Redis setup

```bash
wsl -d Ubuntu
sudo apt update
sudo apt install redis-server -y
sudo systemctl enable redis-server
sudo systemctl start redis-server
sudo systemctl status redis-server
```

`Ctrl+C` বা `q` চেপে status থেকে বের হও, তারপর:

```bash
redis-cli ping
```

`PONG` এলে Redis চলছে ✅

---

## ৩. Project তৈরি

```bash
npx create-nx-workspace@latest wasutech-cache
cd wasutech-cache
npm i -D @nx/nest
npx nx g @nx/nest:app product-service
npm i @nestjs/cache-manager cache-manager @keyv/redis
code .
```

> ⚠️ **`cache-manager-redis-store` ব্যবহার করবে না।** নতুন `cache-manager`-এর সাথে এটি কাজ করে না। কোনো error দেখায় না, কিন্তু data Redis-এ না গিয়ে app-এর **memory**-তে থাকে। এর বদলে `@keyv/redis`।

---

## ৪. Code

### `product-service/src/app/fake-db.ts`

```ts
export const products = [
  { id: 1101, name: 'Macbook Pro', price: 25000 },
  { id: 1102, name: 'iPhone 17', price: 17000 },
  { id: 1103, name: 'iPad Pro', price: 20000 },
];
```

### `product-service/src/app/app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { CacheModule } from '@nestjs/cache-manager';
import { createKeyv } from '@keyv/redis';

@Module({
  imports: [
    CacheModule.registerAsync({
      isGlobal: true,
      useFactory: async () => {
        const keyv = createKeyv('redis://localhost:6379');
        // এটি না থাকলে Redis বন্ধ হলে পুরো app crash করতে পারে
        keyv.on('error', (err) => console.error('Redis error:', err.message));

        return {
          stores: [keyv],
          ttl: 60_000, // millisecond-এ, অর্থাৎ ৬০ সেকেন্ড
        };
      },
    }),
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

### `product-service/src/app/app.service.ts`

```ts
import { Injectable, Inject } from '@nestjs/common';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import type { Cache } from 'cache-manager';
import { products } from './fake-db';

@Injectable()
export class AppService {
  constructor(@Inject(CACHE_MANAGER) private readonly cacheManager: Cache) {}

  async getProducts(id: number) {
    const cacheKey = `product:${id}`;
    const cachedProduct = await this.cacheManager.get(cacheKey);

    if (cachedProduct) {
      console.log('Cache Hit');
      return cachedProduct;
    }
    console.log('Cache Miss');

    const product = products.find((p) => p.id === id);
    if (!product) {
      return { message: 'Product not found!' };
    }
    await this.cacheManager.set(cacheKey, product);
    return product;
  }

  async updateProduct(id: number, price: number) {
    const product = products.find((p) => p.id === id);
    if (!product) {
      return { message: 'Product not found!' };
    }
    product.price = price; // database update
    await this.cacheManager.set(`product:${id}`, product); // cache update
    console.log('Cache Updated');
    return { message: 'Product update successfully!', product };
  }
}
```

### `product-service/src/app/app.controller.ts`

```ts
import { Controller, Get, Param, Patch } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get('products/:id')
  async getProduct(@Param('id') id: string) {
    return this.appService.getProducts(Number(id));
  }

  @Patch('products/:id/:price')
  async updateProduct(
    @Param('id') id: string,
    @Param('price') price: string,
  ) {
    return this.appService.updateProduct(Number(id), Number(price));
  }
}
```

---

## ৫. Cache Hit ও Miss test

```bash
npx nx serve product-service
```

```text
http://localhost:3000/api/products/1101
```

প্রথমবার terminal-এ `Cache Miss`, ৬০ সেকেন্ডের মধ্যে আবার করলে `Cache Hit`।

<img width="583" height="199" alt="Cache Hit ও Miss" src="https://github.com/user-attachments/assets/d998268b-24e8-4c8c-b43b-7c0a9250c138" />

### Redis-এ সত্যিই আছে কিনা দেখো

```bash
redis-cli --scan
redis-cli get product:1101
redis-cli ttl product:1101
```

`product:1101` দেখালে data আসলেই Redis-এ যাচ্ছে।

---

## ৬. Thunder Client দিয়ে update test

VS Code-এর Extensions থেকে **Thunder Client** install করো।

<img width="1344" height="463" alt="Thunder Client extension" src="https://github.com/user-attachments/assets/25815641-8b47-4c7a-9827-cd671b4e9a78" />

`Ctrl+Shift+R` চেপে নতুন request খোলো। Login/signup চাইলে করে নাও।

| Method | URL |
|---|---|
| `GET` | `http://localhost:3000/api/products/1101` |
| `PATCH` | `http://localhost:3000/api/products/1101/30000` |
| `GET` | `http://localhost:3000/api/products/1101` |

শেষ `GET`-এ নতুন দাম আসবে, আর terminal-এ `Cache Hit`।

<img width="1550" height="488" alt="Thunder Client test 1" src="https://github.com/user-attachments/assets/a51842b4-3da0-47d6-95db-3d9a0d47fecb" />

<img width="1551" height="521" alt="Thunder Client test 2" src="https://github.com/user-attachments/assets/1f5a9174-2c0c-4410-83e5-7b58f3674916" />

---

## ৭. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| `redis-cli --scan`-এ কিছু নেই | `stores: [keyv]` আছে কিনা, ৬০ সেকেন্ড পার হয়ে গেছে কিনা |
| `Redis error: ECONNREFUSED` | `sudo systemctl start redis-server` |
| Restart-এর পরও নতুন দাম দেখাচ্ছে | Fake DB reset হয়, কিন্তু Redis-এর cache TTL পর্যন্ত থাকে |

---

## ৮. আরও ভালো করতে

### Redis বন্ধ থাকলে request যেন আটকে না যায়

Redis বন্ধ থাকলে `set()` connection ফিরে না আসা পর্যন্ত অপেক্ষা করতে পারে। Time limit দাও:

```ts
private async safeSet(key: string, value: unknown) {
  await Promise.race([
    this.cacheManager.set(key, value).catch(() => undefined),
    new Promise((res) => setTimeout(res, 500)),
  ]);
}
```

তারপর `this.cacheManager.set(...)`-এর বদলে `this.safeSet(...)` ব্যবহার করো।

> Update-এর সময় cache লেখা না গেলে Redis-এ পুরোনো দাম থেকে যেতে পারে, TTL শেষ না হওয়া পর্যন্ত।

### অন্যান্য

- `price` validate করো (যেমন `ParseIntPipe`), নাহলে `abc` দিলে দাম `NaN` হবে।
- Product না পেলে `NotFoundException` দাও।
- Redis-এর ঠিকানা environment variable থেকে নাও।
