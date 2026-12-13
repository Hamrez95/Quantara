# Experience specification · FR03–06

## معماری و متن فارسی

کاربر باید در اولین نگاه بفهمد آیا فرصت معتبری هست، چرا و تا چه زمانی. جزئیات فنی در بخش تحلیل و عیب‌یابی قرار می‌گیرند. هیچ دکمه‌ای سفارش به صرافی نمی‌فرستد.

|صفحه|ترتیب محتوا از بالا به پایین|عمل اصلی|
|---|---|---|
|خانه|تازگی و پوشش بازار، حداکثر سه فرصت متفاوت، ریسک باقی‌مانده|مشاهده تحلیل|
|بازارها|علاقه‌مندی، طلا، نفت، کریپتو، جست‌وجو، وضعیت جلسه و نام قرارداد|افزودن به واچ‌لیست|
|فرصت‌ها|آماده بررسی، در انتظار، فعال دستی، تاریخچه و فیلترها|تنظیم هشدار|
|ژورنال|معاملات ثبت‌شده، نتایج فرضی جداگانه، فیلتر دوره و استراتژی|ثبت دستی و خروجی گرفتن|

پروفایل از بالای صفحه باز می‌شود. در موبایل چهار مقصد با برچسب ثابت و در دسکتاپ نوار کناری نمایش داده شود. بازگشت از تحلیل باید فیلتر و موقعیت اسکرول قبلی را حفظ کند.

### کارت فرصت

۱. نماد، بازار، جهت، تایم‌فریم و زمان باقی‌مانده  
۲. محدوده ورود، قیمت مرجع، حد ضرر، اهداف و نسبت خالص سود به زیان  
۳. حجم، ارزش معامله، وجه تضمین و زیان تخمینی با واحد واضح  
۴. دلیل تحلیل و شرط ابطال به زبان ساده  
۵. مشاهده نمودار، تنظیم هشدار، ثبت دستی یا نادیده گرفتن

روی نمودار محدوده ورود آبی، حد ضرر قرمز و هدف‌ها سبز باشند. هر سطح برچسب، الگوی خط و معادل متنی داشته باشد. داده زمان صدور ثابت بماند و قیمت زنده جدا نمایش داده شود. اندیکاتورهای پیشرفته اختیاری‌اند.

|State|Persian copy|English copy|
|---|---|---|
|Partial|۱۹ نماد از ۲۰ نماد بررسی شد. جزئیات خطا|19 of 20 symbols checked. View errors|
|Stale|قیمت قدیمی است. پیشنهاد ورود متوقف شد.|Price is stale. Entry suggestions paused.|
|Unknown exposure|برای محاسبه حجم، معاملات باز را به‌روز کن.|Update open trades to calculate size.|
|Missed|قیمت از محدوده ورود عبور کرده است.|Price has moved beyond the entry zone.|
|Manual|ثبت در ژورنال، بدون ارسال سفارش|Log in journal only|
|No data|داده بازار در دسترس نیست. تلاش دوباره|Market data unavailable. Retry|

## Visual acceptance

Start with dark canvas #0B0F14, surface #131A23, accent #4F8CFF, positive #24C78E, negative #F05B69, warning #F4B740, primary text #F1F5F9 and secondary #94A3B8. Define semantic light equivalents. Verify actual contrast before adoption. Use Vazirmatn, Inter and tabular digits where licensed, with offline fallbacks. Use logical spacing on an 8-unit grid, minimum 48 logical pixel targets, explicit keyboard focus, isolated LTR numeric spans, accessible labels and reduced motion. No color-only decisions.

Test both locales and themes at 320/390/768/1440 logical pixels and 100/200% text. Capture empty, loading, offline, partial, denied notification, error, success and expired states. Record whether a new user can identify an eligible idea, explain loss versus margin and log a fill without thinking an order was sent.
