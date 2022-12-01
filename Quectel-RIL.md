1. Get libril.so  libreference-ril.so from Quectel
1.a  online adb pusb to /vendor/lib64
1.b  integrate in AOSP
* place Quectel driver in ${AOSP}/hardware/ril/quectel/
* delete libril/Android.mk  ( because we need to use Quectel libril )
* don't define ENABLE_VENDOR_RIL_SERVICE
### set property in device.mk
```
PRODUCT_PROPERTY_OVERRIDES += \
    persist.vendor.radio.apm_sim_not_pwdn=1 \
    persist.vendor.radio.sib16_support=1 \
    persist.vendor.radio.custom_ecc=1 \
    rild.libpath=/vendor/lib64/hw/libreference-ril.so \
    vendor.rild.libpath=/vendor/lib64/hw/libreference-ril.so \
    vendor.rild.libargs=-d/dev/ttyUSB2 \
    persist.vendor.radio.procedure_bytes=SKIP
    persist.radio.multisim.config=ssss
    persist.vendor.radio.rat_on=combine
```
*alt way to set lib hardcode
### (option) hardcode in rild
```
diff --git a/rild/rild.c b/rild/rild.c
index 781db78..778e27d 100644
--- a/rild/rild.c
+++ b/rild/rild.c
@@ -114,7 +114,7 @@ int main(int argc, char **argv) {
     // functions returned by ril init function in vendor ril
     const RIL_RadioFunctions *funcs;
     // lib path from rild.libpath property (if it's read)
-    char libPath[PROPERTY_VALUE_MAX];
+    char libPath[PROPERTY_VALUE_MAX] = "vendor/lib64/libreference-ril-quectel.so";
     // flat to indicate if -- parameters are present
     unsigned char hasLibArgs = 0;

@@ -162,8 +167,10 @@ int main(int argc, char **argv) {
             rilLibPath = libPath;
         }
     }
+#endif

-    dlHandle = dlopen(rilLibPath, RTLD_NOW);
+    //dlHandle = dlopen(rilLibPath, RTLD_NOW);
+    dlHandle = dlopen(libPath, RTLD_NOW);

     if (dlHandle == NULL) {
         RLOGE("dlopen failed: %s", dlerror());
@@ -197,9 +204,9 @@ int main(int argc, char **argv) {
         argc = argc -i + 1;
     } else {
         static char * newArgv[MAX_LIB_ARGS];
-        static char args[PROPERTY_VALUE_MAX];
+        static char args[PROPERTY_VALUE_MAX] = "-d /dev/ttyUSB2";
         rilArgv = newArgv;
-        property_get(LIB_ARGS_PROPERTY, args, "");
+        //property_get(LIB_ARGS_PROPERTY, args, "");
         argc = make_argv(args, rilArgv);

@@ -226,7 +233,7 @@ int main(int argc, char **argv) {

     rilc_thread_pool();

-done:
+//done:
     RLOGD("RIL_Init starting sleep loop");
     while (true) {
         sleep(UINT32_MAX);
```
* set iRadio interface in manifest.xml
### IRadio 1.4 manifest.xml
```
    <hal format="hidl">
        <name>android.hardware.radio</name>
       <transport>hwbinder</transport>
        <version>1.4</version>
        <interface>
            <name>IRadio</name>
            <instance>slot1</instance>
            <instance>slot2</instance>
        </interface>
        <fqname>@1.2::ISap/slot1</fqname>
        <fqname>@1.2::ISap/slot2</fqname>
     </hal>
     <hal format="hidl">
        <name>android.hardware.radio.config</name>
        <transport>hwbinder</transport>
        <version>1.1</version>
        <interface>
            <name>IRadioConfig</name>
            <instance>default</instance>
       </interface>
     </hal>
```
### IRadio 1.5 manifest.xml
```
   <hal format="hidl">
       <name>android.hardware.radio</name>
       <transport>hwbinder</transport>
       <version>1.4</version>
       <interface>
            <name>IRadio</name>
            <instance>slot1</instance>
            <instance>slot2</instance>
       </interface>
       <fqname>@1.2::ISap/slot1</fqname>
       <fqname>@1.2::ISap/slot2</fqname>
    </hal>
    <hal format="hidl">
       <name>android.hardware.radio.config</name>
       <transport>hwbinder</transport>
       <version>1.1</version>
       <interface>
           <name>IRadioConfig</name>
           <instance>default</instance>
      </interface>
    </hal>
    <hal format="hidl">
        <name>android.hardware.secure_element</name>
        <transport>hwbinder</transport>
        <fqname>@1.2::ISecureElement/SIM1</fqname>
        <fqname>@1.2::ISecureElement/SIM2</fqname>
    </hal>

```
### enable voice in device overlay
```
--- a/overlay/frameworks/base/core/res/res/values/config.xml
+++ b/overlay/frameworks/base/core/res/res/values/config.xml
@@ -22,10 +22,10 @@
 <resources>

     <!-- This device is not "voice capable"; it's data-only. -->
-    <bool name="config_voice_capable">false</bool>
+    <bool name="config_voice_capable">true</bool>

     <!-- This device does not allow sms service. -->
-    <bool name="config_sms_capable">false</bool>
+    <bool name="config_sms_capable">true</bool>

     <!-- Separate software navigation bar required on this device. -->
     <bool name="config_showNavigationBar">true</bool>
@@ -38,6 +38,7 @@
          does not require auto-restore. -->
     <!-- the 6th element indicates boot-time dependency-met value. -->
     <string-array translatable="false" name="networkAttributes">
+       <item>"mobile,0,0,1,-1,true"</item>
         <item>"wifi,1,1,1,-1,true"</item>
         <item>"ethernet,9,9,2,-1,true"</item>
     </string-array>
```
### raw_ip permission in uevent.rc
```
/sys/class/net/wwan0/qmi/raw_ip 0660 system system
```
### add telephony in device mk
```
$(call inherit-product, $(SRC_TARGET_DIR)/product/full_base_telephony.mk)
```