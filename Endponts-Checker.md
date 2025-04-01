# Vehicle Endpoints
Get All Vehicles
Code
`GET /api/vehicles`
Response:

JSON
[
  {
    "id": "number",
    "make": "string",
    "model": "string",
    "year": "number",
    "vin": "string",
    "licensePlate": "string",
    "currentMileage": "number"
  }
]
`Get Vehicle Details`
Code
GET /api/vehicles/{id}
Response:

JSON
{
  "id": "number",
  "make": "string",
  "model": "string",
  "year": "number",
  "vin": "string",
  "licensePlate": "string",
  "purchaseDate": "date",
  "currentMileage": "number",
  "notes": "string",
  "maintenanceRecords": [
    {
      "id": "number",
      "serviceDate": "date",
      "serviceType": "string",
      "description": "string",
      "cost": "number",
      "mileage": "number"
    }
  ],
  "scheduledMaintenance": [
    {
      "id": "number",
      "serviceType": "string",
      "dueDate": "date",
      "dueMileage": "number",
      "isCompleted": "boolean"
    }
  ]
}
`Create Vehicle`
Code
POST /api/vehicles
Request:

JSON
{
  "make": "string",
  "model": "string",
  "year": "number",
  "vin": "string",
  "licensePlate": "string",
  "purchaseDate": "date",
  "currentMileage": "number",
  "notes": "string"
}
`Maintenance Endpoints`
Get Maintenance Records
Code
GET /api/vehicles/{vehicleId}/maintenance
Response:

JSON
[
  {
    "id": "number",
    "serviceDate": "date",
    "serviceType": "string",
    "description": "string",
    "cost": "number",
    "mileage": "number",
    "serviceProvider": "string"
  }
]
`Create Maintenance Record`
Code
POST /api/vehicles/{vehicleId}/maintenance
Request:

JSON
{
  "serviceDate": "date",
  "serviceType": "string",
  "description": "string",
  "cost": "number",
  "mileage": "number",
  "serviceProvider": "string"
}
`Schedule Maintenance`
Code
POST /api/vehicles/{vehicleId}/schedule
Request:

JSON
{
  "serviceType": "string",
  "dueDate": "date",
  "dueMileage": "number",
  "notes": "string"
}