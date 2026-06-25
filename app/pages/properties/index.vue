<template>
  <h1>Portfolio</h1>

  <button>Import</button>

  <!-- Menu Navs -->
  <div>
    <span>Properties</span>
    <span>Units</span>
    <span>Keys & Locks</span>
    <span>Equipment</span>
    <span>Inspection</span>
  </div>

  <!-- Properties -->
  <div>
    <span>Properties</span>
    <span>Total 19</span>
    <input type="text" placeholder="Search properties" name="" id="" />
    <button>Property Type</button>
    <button>Property Status</button>
  </div>

  <table>
    <thead>
      <tr>
        <th>Property</th>
        <th>Type</th>
        <th>Status</th>
        <th>Units</th>
        <th>Occupancy Rate</th>
        <th>Balance</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, index) in properties" :key="index">
        <td>{{ item.property }}</td>
        <td>{{ item.type }}</td>
        <td>{{ item.status }}</td>
        <td>{{ item.units }}</td>
        <td>{{ item.occupancyRate }}</td>
        <td>${{ item.balance }}</td>
      </tr>
    </tbody>
  </table>

  <!-- Units -->

  <div>
    <span>Units</span>
    <span>Total 19</span>
    <input type="text" placeholder="Search properties" name="" id="" />
    <button>Property Type</button>
    <button>Property Status</button>
  </div>

  <table>
    <thead>
      <tr>
        <th>Property</th>
        <th>Type</th>
        <th>Status</th>
        <th>Units</th>
        <th>Occupancy Rate</th>
        <th>Balance</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, index) in properties" :key="index">
        <td>{{ item.property }}</td>
        <td>{{ item.type }}</td>
        <td>{{ item.status }}</td>
        <td>{{ item.units }}</td>
        <td>{{ item.occupancyRate }}</td>
        <td>${{ item.balance }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
definePageMeta({
  layout: false,
});

const properties = [
  {
    property: "123 3rd St. NE, Boardman, 97818, US",
    type: "Commercial",
    status: "Occupied",
    units: 5,
    occupancyRate: 95,
    balance: 6000,
  },
  {
    property: "123 3rd St. NE, Boardman, 97818, US",
    type: "Commercial",
    status: "Occupied",
    units: 5,
    occupancyRate: 95,
    balance: 6000,
  },
  {
    property: "123 3rd St. NE, Boardman, 97818, US",
    type: "Commercial",
    status: "Occupied",
    units: 5,
    occupancyRate: 95,
    balance: 6000,
  },
];
</script>
