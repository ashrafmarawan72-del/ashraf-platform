const CACHE_NAME = 'ashraf-platform-v1';
const ASSETS_TO_CACHE = [
  '/ashraf-platform/',
  '/ashraf-platform/index.html',
  '/ashraf-platform/manifest.json'
];

// تثبيت ملف الخدمة وحفظ الملفات الأساسية
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS_TO_CACHE);
    })
  );
  self.skipWaiting();
});

// تفعيل التحديثات الجديدة وحذف الكاش القديم فوراً
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) => {
      return Promise.all(
        keys.filter((key) => key !== CACHE_NAME).map((key) => caches.delete(key))
      );
    })
  );
  self.clients.claim();
});

// جلب البيانات من الإنترنت أولاً لضمان وصول أحدث الدروس والاختبارات للطلاب
self.addEventListener('fetch', (event) => {
  event.respondWith(
    fetch(event.request)
      .then((response) => {
        const responseClone = response.clone();
        caches.open(CACHE_NAME).then((cache) => {
          cache.put(event.request, responseClone);
        });
        return response;
      })
      .catch(() => caches.match(event.request))
  );
});