Error seen:

```
FAILED: ninja: '/commonsys-intf/telephony/build/telephony_product_privapp-permissions-qti.xml', needed by 'out/target/product/msm8998/system/product/etc/permissions/telephony_product_privapp-permissions-qti.xml', missing and no known rule to make it
```

Grepping the code we find two references, and nothing else:

```
device/qcom/common/common64.mk:PRODUCT_COPY_FILES += $(QCPATH)/commonsys-intf/telephony/build/telephony_product_privapp-permissions-qti.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/telephony_product_privapp-permissions-qti.xml
device/qcom/common/common.mk:PRODUCT_COPY_FILES += $(QCPATH)/commonsys-intf/telephony/build/telephony_product_privapp-permissions-qti.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/telephony_product_privapp-permissions-qti.xml
```

But /device/qcom/common/privapp-permissions-qti.xml already defines all of these as well. So for the system partition we're good, but if something goes on the vendor partition we will need this as well. But since it<s not provided ... do we actually have packages on the vendor partition requiring these permissions, or can we just get rid of it?