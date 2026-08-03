
# Vehicle

A vehicle that is being rented from an automobile rental company.

*This model accepts additional fields of type Object.*

## Structure

`Vehicle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `VehicleType` | `String` | Optional | - | String getVehicleType() | setVehicleType(String vehicleType) |
| `Manufacturer` | `String` | Optional | - | String getManufacturer() | setManufacturer(String manufacturer) |
| `Model` | `String` | Optional | - | String getModel() | setModel(String model) |
| `NumDoors` | `Integer` | Optional | Number of doors the vehicle has. | Integer getNumDoors() | setNumDoors(Integer numDoors) |
| `PassengerCapacity` | `Integer` | Optional | Number of passengers (excluding driver) that the vehicle can hold.<br><br>> Example: A four seat car can hold 3 passengers.<br><br>**Constraints**: `>= 0`, `<= 100` | Integer getPassengerCapacity() | setPassengerCapacity(Integer passengerCapacity) |
| `Airconditioned` | `Boolean` | Optional | If vehicle has air conditioning. | Boolean getAirconditioned() | setAirconditioned(Boolean airconditioned) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Vehicle;
import java.io.IOException;

Vehicle vehicle = new Vehicle.Builder(
    "Standard-Sized SUV"
)
.vehicleType("SUV")
.manufacturer("Ford")
.model("Explorer")
.numDoors(5)
.passengerCapacity(5)
.airconditioned(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

