r
## (K-7) MLE optimization
res <- fit$algTheta(
  x = x0,                           # نقطه شروع اولیه (از مرحله K-4)
  fun = function(x, fX, fy, optimizeP, useLambda, penval) {
    # اعمال تابع هدف fitFun به صورت برداری روی تمام سطرهای x
    apply(x, 1, fitFun, fX, fy, optimizeP, useLambda, penval)
  },
  lower = LowerTheta,               # حدود پایین جستجو
  upper = UpperTheta,               # حدود بالای جستجو
  control = opts,                   # تنظیمات کنترل (بودجه، تعداد ارزیابی‌ها و غیره)
  fX = A,                           # ماتریس فاصله (از مرحله K-3)
  fy = fit$y,                       # پاسخ‌های y
  optimizeP = fit$optimizeP,        # آیا p بهینه‌سازی شود؟
  useLambda = fit$useLambda,        # آیا nugget/λ استفاده شود؟
  penval = penval                   # مقدار جریمه (از مرحله K-4)
)
