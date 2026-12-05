# Reqable APK Builder

GitHub Actions workflow that downloads an APK, patches it so Reqable can
capture its HTTPS traffic (network security config trusting user CAs +
Frida Gadget bypass script), signs it, verifies it statically, and uploads
it as a build artifact. No emulator is used.

## Usage (English)

1. Go to the **Actions** tab → **Reqable APK Builder** → **Run workflow**.
2. Fill in the inputs (below) and run.
3. Download the artifact (named `Reqable-<package>`, kept for 14 days) and
   install the APK. Uninstall the original app first if Android refuses the
   install because the signature changed.

| Input | Default | Meaning |
| --- | --- | --- |
| `app_identifier` | — | Package name (e.g. `com.example.app`), Google Drive link, or direct APK/XAPK/APKS link |
| `bypass_ssl` | `true` | Patch the network security config to trust system + user CAs |
| `inject_frida` | `true` | Inject Frida Gadget (as `libreqable_helper.so`) with the bypass script: Tigon, OkHttp, WebView, Apache HttpClient, TrustKit, generic Java TLS, and native BoringSSL/OpenSSL exported symbols |
| `reqable_proxy_host` | *(empty)* | Optional Reqable proxy host/IP (e.g. `192.168.1.10`). Empty = off. Forces app traffic via this proxy; needs `inject_frida` |
| `reqable_proxy_port` | *(empty)* | Reqable proxy port (e.g. `9000`); required when `reqable_proxy_host` is set |
| `target_abi` | `auto` | `auto` keeps every native ABI in the APK (safest). `arm64-v8a` drops other ABIs for a much smaller APK (modern phones only) |
| `remove_chinese_resources` | `false` | Remove Chinese (zh) language resources via a guarded apktool rebuild; if the rebuild fails, resources are kept |
| `add_missing_network_security_config` | `true` | If the app has no network security config, add one via a guarded apktool rebuild; falls back to a warning |
| `optimize_resources` | `false` | Run `aapt2 optimize` before signing; falls back to unoptimized on failure |
| `aggressive_transport` | `false` | Aggressive transport forcing: disable QUIC/DoH, force Tigon HTTP/2, NoiseGate/Ohai off, native `X509_verify_cert`. Can break normal connectivity/voice — only enable if Reqable capture fails without it |

The run summary shows package, version, original vs final size, ABIs kept,
and which patches were applied or skipped.

## ব্যবহার (বাংলা)

1. **Actions** ট্যাব → **Reqable APK Builder** → **Run workflow**-তে যাও।
2. ইনপুটগুলো দিয়ে workflow চালাও।
3. Artifact (`Reqable-<package>`, ১৪ দিন থাকবে) ডাউনলোড করে APK ইনস্টল করো।
   Signature বদলে যাওয়ায় ইনস্টল না হলে আগে মূল অ্যাপটি uninstall করো।

| ইনপুট | ডিফল্ট | অর্থ |
| --- | --- | --- |
| `app_identifier` | — | প্যাকেজ নাম, Google Drive লিংক, অথবা সরাসরি APK/XAPK/APKS লিংক |
| `bypass_ssl` | `true` | User CA বিশ্বাস করতে network security config প্যাচ করা |
| `inject_frida` | `true` | Frida Gadget (`libreqable_helper.so` নামে) ও bypass script ঢোকানো: Tigon, OkHttp, WebView, Apache HttpClient, TrustKit, generic Java TLS, native BoringSSL/OpenSSL |
| `reqable_proxy_host` | *(খালি)* | ঐচ্ছিক Reqable proxy host/IP (যেমন `192.168.1.10`)। খালি = বন্ধ। অ্যাপের ট্র্যাফিক এই proxy দিয়ে পাঠাতে বাধ্য করে; `inject_frida` লাগবে |
| `reqable_proxy_port` | *(খালি)* | Reqable proxy port (যেমন `9000`); host দিলে এটা আবশ্যক |
| `target_abi` | `auto` | `auto` = সব ABI রাখা (নিরাপদ)। `arm64-v8a` = অন্য ABI বাদ দিয়ে APK অনেক ছোট করা (শুধু আধুনিক ফোনে চলবে) |
| `remove_chinese_resources` | `false` | Chinese (zh) ভাষার resource সরানো; rebuild ব্যর্থ হলে resource থেকে যাবে |
| `add_missing_network_security_config` | `true` | অ্যাপে network security config না থাকলে যোগ করা; ব্যর্থ হলে warning দেবে |
| `optimize_resources` | `false` | Signing-এর আগে `aapt2 optimize` চালানো |
| `aggressive_transport` | `false` | Aggressive transport forcing: QUIC/DoH বন্ধ, Tigon HTTP/2 জোর করে চালু, NoiseGate/Ohai বন্ধ, native `X509_verify_cert`। স্বাভাবিক connectivity/voice ভাঙতে পারে — Reqable capture না হলে তবেই চালু করো |

## Limitations / সীমাবদ্ধতা

- The APK is re-signed, so its signature differs from the original:
  updates over the original app, Play Integrity, and signature checks may
  fail. / APK আবার সাইন করা হয়, তাই মূল অ্যাপের ওপর update বা Play
  Integrity কাজ নাও করতে পারে।
- Frida Gadget injection supports `arm64-v8a` and `armeabi-v7a` only.
  x86-only APKs fail with a clear error instead of crashing at runtime.
- If the app has no `networkSecurityConfig` and the guarded resource
  rebuild fails, the config is not added (a warning is shown); the Frida
  hooks still apply.
- Native certificate pinning may still block capture when BoringSSL is
  statically linked without exported symbols (common in Flutter/Cronet
  builds); the script hooks exported native symbols only, no fragile
  byte-pattern scanning. / BoringSSL statically linked থাকলে ও exported
  symbol না থাকলে native pinning capture আটকাতে পারে।
- QUIC/HTTP3 and DNS-over-HTTPS are disabled where hookable (Cronet,
  OkHttp) so traffic falls back to interceptable TCP/TLS; stacks that
  cannot be hooked may still bypass Reqable.
- Play Integrity / SafetyNet cannot be bypassed by this workflow; the
  re-signed APK will fail those checks.
- Patched APKs trust user CAs and cleartext traffic: use them only for
  testing your own apps, do not distribute them.
