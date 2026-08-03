
# Buyer Fingerprint

Buyer fingerprint data.

*This model accepts additional fields of type Object.*

## Structure

`BuyerFingerprint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DeviceOs` | [`DeviceOs`](../../doc/models/device-os.md) | Optional | The device operating system. | DeviceOs getDeviceOs() | setDeviceOs(DeviceOs deviceOs) |
| `Cpu` | [`Cpu`](../../doc/models/cpu.md) | Optional | Get type of CPU architecture from user-agent string. | Cpu getCpu() | setCpu(Cpu cpu) |
| `BrowserInfo` | [`BrowserInfo`](../../doc/models/browser-info.md) | Optional | Information about the browser a buyer is using during their purchase. | BrowserInfo getBrowserInfo() | setBrowserInfo(BrowserInfo browserInfo) |
| `NetworkInfo` | [`NetworkInfo`](../../doc/models/network-info.md) | Optional | Information about the users ip. | NetworkInfo getNetworkInfo() | setNetworkInfo(NetworkInfo networkInfo) |
| `Fingerprints` | [`List<Fingerprint>`](../../doc/models/fingerprint.md) | Optional | - | List<Fingerprint> getFingerprints() | setFingerprints(List<Fingerprint> fingerprints) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BrowserInfo;
import app.cellpoint.us.api.payments.models.BuyerFingerprint;
import app.cellpoint.us.api.payments.models.Capabilities;
import app.cellpoint.us.api.payments.models.Cpu;
import app.cellpoint.us.api.payments.models.DeviceOs;
import app.cellpoint.us.api.payments.models.Fingerprint;
import app.cellpoint.us.api.payments.models.NetworkInfo;
import app.cellpoint.us.api.payments.models.Screen;
import java.io.IOException;
import java.util.Arrays;

BuyerFingerprint buyerFingerprint = new BuyerFingerprint.Builder()
    .deviceOs(DeviceOs.IOS)
    .cpu(new Cpu.Builder(
        "architecture4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .browserInfo(new BrowserInfo.Builder(
        false,
        "language0",
        new Screen.Builder(
            38,
            58,
            32
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        "userAgent4",
        new Capabilities.Builder()
            .supportsApplePay(false)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .networkInfo(new NetworkInfo.Builder()
        .ipAddress("ipAddress2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .fingerprints(Arrays.asList(
        new Fingerprint.Builder(
            "Accertify",
            "1234567890"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

