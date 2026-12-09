## অনলাইন অর্ডারে Union আর Intersection একসঙ্গে কিভাবে কাজ করে?

ধরো, তোমার দোকানে কেউ বই অর্ডার করলে তাকে জানতে হবে বইটা কখন পৌঁছাবে। কেউ ফোনে খবর চায়, কেউ email এ। ক্রেতা যে মাধ্যমেই বেছে নিক, কোন অর্ডারের কথা বলা হয়েছে সেটা জানতে অর্ডার নাম্বার লাগবেই। এই দুটি নিয়মের সঙ্গে বুঝাতে TypeScript এ Union আর Intersection ব্যবহার করা যায়। 

## অর্ডারের তথ্য কিভাবে সাজাব?
```ts
type Contact =
  | {via: "phone"; phone: string }
  | {via: "email"; email: string }

type Order ={ orderId: number } & Contact;

const bookOrder: order = {
    orderId: 42,
    via: "email",
    email: "ruhul.csee@gmail.com",

};
```
`Contact`