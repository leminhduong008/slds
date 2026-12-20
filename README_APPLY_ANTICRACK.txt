HUONG DAN AP PATCH CHONG BE KHOA (ban 1.4.0)
=============================================

1. NOI DUNG GOI
---------------
File moi:
  app/sources/MDProtect.h
  app/sources/MDProtect.mm            chong debug / hook / patch binary
  app/sources/MDLicenseStore.h
  app/sources/MDLicenseStore.mm       ban ghi license trong Keychain + kiem tra chu ky server
  app/sources/MDObfuscate.h           giai ma chuoi luc chay
  app/sources/MDStrings.generated.h   mang byte da XOR (do tools/mdstrgen.py sinh ra)
  tools/mdstrgen.py                   sinh lai MDStrings.generated.h
  tools/mdprotect_seal.py             bam __TEXT,__text va ghi seal sau khi link
  tools/build_local.sh                build arm64 tren Linux + seal + ky + dong goi IPA
  tools/sdkstubs/sys/fileport.h       stub cho <sys/fileport.h> khi build tren Linux

File sua:
  app/sources/MDLicenseClient.mm      Keychain thay NSUserDefaults, chuoi duoc che,
                                      kiem tra sig bat buoc, cua so offline 72h
  app/sources/MDLicenseGate.h/.mm     audit luc khoi dong + nhip kiem tra 4s + installAntiCrack
  app/sources/MainApplicationDelegate.mm   goi installAntiCrack truoc khi mo khoa
  esp/hud/HUDApp.mm                   PID_PATH dung chuoi C (@PID_PATH khi can NSString)
  esp/hud/HUDSpawn.m                  nhu tren
  remote/RemoteCall.m                 them #include <sys/mman.h> (MAP_PRIVATE/MAP_ANON)

2. AP VAO SOURCE CO SAN
-----------------------
  unzip PATCH_ANTICRACK_20261220.zip -d /tmp/patch
  cp -a /tmp/patch/app /tmp/patch/tools /tmp/patch/esp /tmp/patch/remote <thu_muc_source>/

Khong can sua Makefile: Makefile.app da build bang wildcard app/sources/*.

3. BUILD
--------
  cd <thu_muc_source>
  python3 tools/mdstrgen.py          # chi can khi doi chuoi
  bash tools/build_local.sh          # -> /tmp/sol-build/stage/Solution.ipa

Sua duong dan cong cu bang bien moi truong neu may khac:
  MD_SDK=/duong/dan/iPhoneOS16.5.sdk
  MD_CLANG=/duong/dan/clang
  MD_LD=/duong/dan/ld64.lld
  MD_RCODESIGN=/duong/dan/rcodesign
  ARCH="arm64 arm64e"                # build 2 slice (can SDK co arm64e)
  MD_PROTECT=0                       # build dev KHONG co seal (app se tu choi mo)

4. THU TU BAT BUOC KHI BUILD TAY
--------------------------------
  compile -> link -> mdprotect_seal.py -> ky (rcodesign/ldid) -> dong goi

Seal phai chay TRUOC khi ky? Khong bat buoc: seal nam o __DATA,__mdseal con chu ky
nam o __LINKEDIT, nen ky sau khi seal la dung (script dang lam vay).
Nhung neu ban ky lai bang tay sau do thi seal VAN dung, khong phai seal lai.

5. KIEM TRA NHANH
-----------------
  python3 tools/mdprotect_seal.py Payload/Solution.app/Solution --verify
      -> "OK" la seal khop; "MISMATCH" la binary da bi sua / chua seal
  strings -a Payload/Solution.app/Solution | grep -c "MDLICv1"      -> phai la 0

6. LUU Y
--------
- Doi khoa HMAC hoac URL server: sua trong tools/mdstrgen.py roi chay lai
  python3 tools/mdstrgen.py (KHONG sua tay MDStrings.generated.h).
- Ban 1.4.0 chi co slice arm64. Muon arm64e: ARCH="arm64 arm64e".
- Slot seal = 0 => app tu choi mo. Day la co y: ban build thieu seal la ban
  khong dang tin.
