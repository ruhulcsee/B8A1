# TypeScript-এ `tpye` আর `interface` কখন ব্যবহার করব?

ধরো, তুমি ক্লাসের স্টুডেন্টদের জন্য একটা তালিকা বানাচ্ছ । প্রত্যেক স্টুডেন্ট এর নাম আর রোল থাকবে। TypeScript-এ `tpye` ও `interface` দুটো দিয়েই বলা যায়, নামটা হবে text(string) আর রোলটা হবে সংখ্যা। তাহলে কোনটা বেছে নিবে? সেটা বোঝার জন্য ভাবো, পরে তালিকায় কী বদল আসতে পারে।  

## Student এর তথ্য আর শিফটের পার্থক্য

```ts
type Shift = "morning" | "day";

interface Student {
    name: string;
    roll: number;
}

interface Student {
    shift: Shift;
}

const student: Student = {
    name: "Ruhul",
    roll: 01,
     shift: "morning"
};
```
এখানে প্রথমবার student লেখার সময় শুধু নাম আর রোল রাখা হয়েছিল। পরে shi 