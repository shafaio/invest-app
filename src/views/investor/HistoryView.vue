<script setup>
import Badge from "@/components/Badge.vue";
import formatCurrency from "@/lib/format-currency";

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
    status: "Completed",
  },
  {
    date: new Date().toISOString().split("T")[0],
    type: "Investment",
    amount: 100000,
    status: "Completed",
  },
];
</script>

<template>
  <h1 class="text-2xl font-bold text-blue-800">Yout History Investment</h1>

  <div class="mt-8 overflow-x-auto">
    <div class="min-w-[600px] sm:min-w-full shadow-md rounded-xl">
      <table class="min-w-full table-auto text-sm text-gray-800">
        <thead>
          <tr class="bg-blue-800 text-white text-left">
            <th class="px-4 py-3">No.</th>
            <th class="px-4 py-3">Date</th>
            <th class="px-4 py-3">Type</th>
            <th class="px-4 py-3">Amount</th>
            <th class="px-4 py-3">Status</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="(item, index) in dumyTable"
            :key="index"
            class="odd:bg-slate-50 hover:bg-slate-200 transition-colors text-left"
          >
            <td class="px-4 py-3 font-medium">{{ index + 1 }}.</td>
            <td class="px-4 py-3">
              {{ item.date }}
            </td>
            <td class="px-4 py-3">
              {{ item.type }}
            </td>
            <td class="px-4 py-3">
              {{ formatCurrency(item.amount) }}
            </td>
            <td class="px-4 py-3">
              <Badge :value="item.status" />
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
