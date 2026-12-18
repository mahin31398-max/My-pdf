My PDF Reader প্রকাশের প্রস্তুতি

এই ZIP-এ আছে:
- index.html: তোমার Touch Plus অ্যাপ
- manifest.webmanifest: অ্যাপের নাম, আইকন ও Install তথ্য
- sw.js: Service Worker
- icons/: অ্যাপ আইকন
- privacy-policy.html: Privacy Policy-এর খসড়া

প্রকাশের আগে যা করতে হবে:
১. ZIP extract করে ভেতরের সব ফাইল/ফোল্ডার HTTPS hosting-এ upload করতে হবে।
২. Hosted URL Chrome-এ খুলে সব ফিচার পরীক্ষা করতে হবে।
৩. https://www.pwabuilder.com/ এ URL দিয়ে Android package তৈরি করতে হবে। Play Store-এ AAB upload করবে; APK সরাসরি ফোনে test/install করার জন্য।
৪. PWABuilder-এর assetlinks.json নির্দেশনা মেনে /.well-known/assetlinks.json publish করতে হবে।
৫. Privacy Policy-তে আসল support email বসাতে হবে এবং public HTTPS URL দিতে হবে।
৬. Data safety, target audience, screenshots, app description ইত্যাদি সঠিকভাবে পূরণ করতে হবে।
৭. প্রথমবার PDF library ও font আনতে Internet লাগবে; পরে কিছু resource cache হতে পারে।

গুরুত্বপূর্ণ: এটি PWA-ready package, APK/AAB নয়। Google Play developer account-এর মালিককে কমপক্ষে ১৮ বছর বয়সী হতে হয়। তুমি ১৮ বছরের কম হলে অভিভাবক/যোগ্য প্রাপ্তবয়স্ককে নিজের নামে account খুলে প্রকাশনা ও verification পরিচালনা করতে হবে। বয়স বা পরিচয় সম্পর্কে ভুল তথ্য দেবে না।

Package ID-এর পরামর্শ: com.mypdfreader.app (ব্যবহারের আগে unique কি না যাচাই করবে)।
