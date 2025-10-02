<template>
  <div class="user-dashboard">
    <div class="sidebar">
      <h3>My Dashboard</h3>
      <ul>
        <li :class="{ active: tab === 'orders' }" @click="tab = 'orders'">My Orders</li>
        <li :class="{ active: tab === 'wishlist' }" @click="tab = 'wishlist'">Wishlist</li>
        <li :class="{ active: tab === 'profile' }" @click="tab = 'profile'">Profile</li>
      </ul>
    </div>

    <div class="main-content">
      <UserOrders v-if="tab === 'orders'" />
      <UserWishlist v-if="tab === 'wishlist'" />
      <UserProfile v-if="tab === 'profile'" />
    </div>
  </div>
</template>

<script>
import UserOrders from './UserOrders.vue'
import UserWishlist from './UserWishlist.vue'
import UserProfile from './UserProfile.vue'

export default {
  components: {
    UserOrders,
    UserWishlist,
    UserProfile,
  },
  data() {
    return {
      tab: 'orders'
    }
  },
  mounted() {
    const user = localStorage.getItem('loggedInUser') || sessionStorage.getItem('loggedInUser')
    if (!user) {
      window.showToast('Please log in to access dashboard.')
      this.$router.push('/auth')
    }
  }
}
</script>

<style scoped>
.user-dashboard {
  display: flex;
  min-height: 100vh;
  background: #f8f9fa;
}

.sidebar {
  width: 250px;
  background: #2c3e50;
  color: white;
  padding: 20px;
}

.sidebar h3 {
  text-align: center;
  margin-bottom: 30px;
  color: #42b983;
}

.sidebar ul {
  list-style: none;
  padding: 0;
}

.sidebar li {
  padding: 12px 15px;
  margin-bottom: 5px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.sidebar li:hover {
  background: #34495e;
}

.sidebar li.active {
  background: #42b983;
  font-weight: bold;
}

.main-content {
  flex: 1;
  padding: 30px;
  background: #fff;
}
</style>
