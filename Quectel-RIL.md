1. Get libril.so  libreference-ril.so from Quectel
1.a  online adb pusb to /vendor/lib64
1.b  integrate in AOSP
* place Quectel driver in ${AOSP}/hardware/ril/quectel/
* delete libril/Android.mk  ( because we need to use Quectel libril )
* don't define ENABLE_VENDOR_RIL_SERVICE