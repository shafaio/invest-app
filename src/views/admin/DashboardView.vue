<script setup>
import Badge from "@/components/Badge.vue";
import formatCurrency from "@/lib/format-currency";

const data = [
  {
    title: "Total Investmen Funds",
    total: 100000000,
  },
  {
    title: "Return Anual",
    total: 12000000,
  },
  {
    title: "Daily Return",
    total: 32876,
  },
  {
    title: "Total Returns",
    total: 1000000,
  },
  {
    title: "Devidens Earnings",
    total: 100000000,
  },
];

const dumyTable = [
  {
    date: new Date().toISOString().split("T")[0],
    type: "Investment",
    amount: 100000,
    status: "Completed",
  },
  {
    date: new Date().toISOString().split("T")[0],
    type: "Investment",
    amount: 100000,
    status: "Successful",
  },
  {
    date: new Date().toISOString().split("T")[0],
    type: "Investment",
    amount: 100000,
    status: "Pending",
  },
];
</script>

<template>
  <!-- Card Grid -->
  <div
    class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6 lg:gap-8"
  >
    <div
      v-for="(item, index) in data"
      :key="index"
      class="bg-blue-800 text-white p-4 sm:p-5 rounded-xl shadow-lg"
    >
      <p class="text-base sm:text-lg font-medium">{{ item.title }}</p>
      <span class="mt-4 block text-xl sm:text-2xl font-bold">
        {{ formatCurrency(item.total) }}
      </span>
    </div>
  </div>

  <!-- Table Section -->
  <div class="mt-8 overflow-x-auto">
    <div class="min-w-[600px] sm:min-w-full shadow-md rounded-xl">
      <table class="w-full table-auto text-sm text-gray-800">
        <thead>
          <tr class="bg-blue-800 text-white text-left">
            <th class="px-4 py-3 font-semibold whitespace-nowrap">No.</th>
            <th class="px-4 py-3 font-semibold whitespace-nowrap">Date</th>
            <th class="px-4 py-3 font-semibold whitespace-nowrap">Type</th>
            <th class="px-4 py-3 font-semibold whitespace-nowrap">Amount</th>
            <th class="px-4 py-3 font-semibold whitespace-nowrap">Status</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="(item, index) in dumyTable"
            :key="index"
            class="odd:bg-slate-50 even:bg-white hover:bg-blue-50 transition-colors duration-150"
          >
            <td class="px-4 py-3 text-center">{{ index + 1 }}.</td>
            <td class="px-4 py-3">{{ item.date }}</td>
            <td class="px-4 py-3 capitalize">{{ item.type }}</td>
            <td class="px-4 py-3">{{ formatCurrency(item.amount) }}</td>
            <td class="px-4 py-3">
              <Badge :value="item.status" />
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
