Qasimiya Result — Android Studio Source Project

অ্যাপের নাম: Qasimiya Result
ফলাফল পোর্টাল: https://www.qasimiya.net.bd/student-results/index.php

কাজের ধরন:
- Android WebView অ্যাপ; বর্তমান ওয়েবসাইটের ফলাফল পেজই অ্যাপের ভেতরে খোলে।
- ওয়েবসাইটের বর্তমান শিক্ষাবর্ষ/পরীক্ষা/রোল/৪ সংখ্যার রেজিস্ট্রেশন যাচাই অক্ষত থাকে।
- ফলাফল প্রকাশ হলে আলাদা করে অ্যাপে ডেটা আপলোড করতে হয় না।
- অ্যাপের উপরের প্রিন্ট/PDF বোতাম Android Print service ব্যবহার করে।
- অ্যাপ থেকে অ্যাডমিন লগইন শর্টকাট লুকানো হয়; ওয়েবসাইটের মূল কোড পরিবর্তন করা হয় না।

APK তৈরি:
1. Android Studio ইনস্টল করুন।
2. File > Open থেকে এই ফোল্ডারটি নির্বাচন করুন।
3. Gradle Sync সম্পন্ন করুন।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. APK সাধারণত app/build/outputs/apk/debug/app-debug.apk-এ তৈরি হবে।

গুরুত্বপূর্ণ:
- এই প্যাকেজটি Android Studio-তে খোলার উপযোগী সোর্স প্রজেক্ট; এটি নিজে থেকে APK নয়।
- এই পরিবেশে Android SDK/Gradle ইনস্টল না থাকায় APK কম্পাইল ও ডিভাইসে পরীক্ষা করা হয়নি।
- ইন্টারনেট সংযোগ ছাড়া ফলাফল দেখা যাবে না।
- ওয়েবসাইটে HTTPS চালু থাকতে হবে।
