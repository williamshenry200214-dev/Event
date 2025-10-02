<template>
  <div class="admin-verification-page">
    <h2>🛡️ Admin – Payment Verification</h2>

    <div v-if="pendingOrders.length === 0">
      <p>No pending payment verifications.</p>
    </div>

    <div v-else>
      <div v-for="order in pendingOrders" :key="order.id" class="order-card">
        <h4>🧾 Order #{{ order.id }}</h4>
        <p><strong>Customer:</strong> {{ order.customer.name }} ({{ order.customer.email }})</p>
        <p><strong>Payment Method:</strong> {{ order.paymentInfo.method }}</p>
        <p><strong>Transaction Ref:</strong> {{ order.paymentInfo.details?.reference || 'N/A' }}</p>

        <div v-if="order.paymentInfo.details?.proofUrl">
          <p><strong>Proof:</strong></p>
          <img :src="order.paymentInfo.details.proofUrl" alt="Payment proof" />
        </div>

        <div class="action-buttons">
          <button @click="approve(order.id)" class="btn btn-success">✅ Approve</button>
          <button @click="reject(order.id)" class="btn btn-danger">❌ Reject</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      orders: [],
    }
  },
  computed: {
    pendingOrders() {
      return this.orders.filter(
        (order) =>
          ['bank_transfer', 'crypto'].includes(order.paymentInfo?.method) &&
          order.status === 'processing',
      )
    },
  },
  mounted() {
    this.loadOrders()
  },
  methods: {
    loadOrders() {
      const raw = localStorage.getItem('orders')
      this.orders = raw ? JSON.parse(raw) : []
    },
    updateOrderStatus(id, newStatus) {
      const index = this.orders.findIndex((o) => o.id === id)
      if (index !== -1) {
        this.orders[index].status = newStatus
        localStorage.setItem('orders', JSON.stringify(this.orders))
        this.loadOrders()
        window.showToast(`Order #${id} marked as ${newStatus.toUpperCase()}`)
      }
    },
    approve(id) {
      this.updateOrderStatus(id, 'approved')
    },
    reject(id) {
      this.updateOrderStatus(id, 'rejected')
    },
  },
  watch: {
    orders: {
      handler() {
        // Automatically approve if payment proof exists and method is bank_transfer or crypto
        this.orders.forEach((order) => {
          if (
            ['bank_transfer', 'crypto'].includes(order.paymentInfo?.method) &&
            order.status === 'processing' &&
            order.paymentInfo.details?.proofUrl
          ) {
            this.updateOrderStatus(order.id, 'approved')
          }
        })
      },
      deep: true,
      immediate: true,
    },
  },
}
</script>

<style scoped>
.admin-verification-page {
  max-width: 800px;
  margin: auto;
  padding: 20px;
}
.order-card {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
  background: #f9f9f9;
}
img {
  max-width: 200px;
  margin-top: 10px;
  border-radius: 4px;
}
.action-buttons {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}
.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
.btn-success {
  background: #4caf50;
  color: white;
}
.btn-danger {
  background: #f44336;
  color: white;
}
</style>
