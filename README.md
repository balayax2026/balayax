const C='balayax-1',F=['./', 'index.html', 'manifest.json', 'icon.png', 'https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js', 'https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js', 'https://www.gstatic.com/firebasejs/13.5.1/firebase-firestore.js'];
self.addEventListener('install',e=>{self.skipWaiting();e.waitUntil(caches.open(C).then(c=>c.addAll(F)))});
self.addEventListener('fetch',e=>{const u=e.request.url;if(e.request.method!=='GET'||!(u.startsWith(self.registration.scope)||u.startsWith('https://www.gstatic.com/firebasejs/')))return;
 e.respondWith(fetch(e.request).then(r=>{if(r.ok){const x=r.clone();caches.open(C).then(c=>c.put(e.request,x))}return r}).catch(()=>caches.match(e.request,{ignoreSearch:true})))});
 
