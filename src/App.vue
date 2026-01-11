<template>
  <div class="page">
    <!-- TOP -->
    <div class="top">
      <div class="box">
        <div class="title">Selected user items ({{ selectedUserItems.length }} / 6)</div>
        <div class="items">
          <div
            v-for="item in selectedUserItems"
            :key="item.id"
            class="item"
          >
            {{ item.name }}
          </div>
        </div>
      </div>

      <div class="box">
        <div class="title">Selected shop item</div>
        <div class="items">
          <div v-if="selectedShopItem" class="item">
            {{ selectedShopItem.name }}
          </div>
        </div>
      </div>
    </div>

    <!-- BOTTOM -->
    <div class="bottom">
      <div class="box">
        <div class="title">User items</div>
        <div class="items">
          <div
            v-for="item in userItems"
            :key="item.id"
            class="item"
            :class="{ active: isUserItemSelected(item.id) }"
            @click="toggleUserItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>

      <div class="box">
        <div class="title">Shop items</div>
        <div class="items">
          <div
            v-for="item in shopItems"
            :key="item.id"
            class="item"
            :class="{ active: selectedShopItem?.id === item.id }"
            @click="selectShopItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const userItems = [
  { id: 1, name: 'Shoes 1' },
  { id: 2, name: 'Shoes 2' },
  { id: 3, name: 'Shoes 3' },
  { id: 4, name: 'Shoes 4' },
  { id: 5, name: 'T-shirt 1' },
  { id: 6, name: 'T-shirt 2' },
  { id: 7, name: 'T-shirt 3' },
  { id: 8, name: 'T-shirt 4' }
]

const shopItems = [
  { id: 11, name: 'Jacket 1' },
  { id: 12, name: 'Jacket 2' },
  { id: 13, name: 'Jacket 3' },
  { id: 14, name: 'Jacket 4' },
  { id: 15, name: 'Hoodie 1' },
  { id: 16, name: 'Hoodie 2' },
  { id: 17, name: 'Hoodie 3' },
  { id: 18, name: 'Hoodie 4' }
]

const selectedUserItems = ref([])
const selectedShopItem = ref(null)

function isUserItemSelected(id) {
  return selectedUserItems.value.some(i => i.id === id)
}

function toggleUserItem(item) {
  const index = selectedUserItems.value.findIndex(i => i.id === item.id)

  if (index !== -1) {
    selectedUserItems.value.splice(index, 1)
    return
  }

  if (selectedUserItems.value.length < 6) {
    selectedUserItems.value.push(item)
  }
}

function selectShopItem(item) {
  if (selectedShopItem.value?.id === item.id) {
    selectedShopItem.value = null
  } else {
    selectedShopItem.value = item
  }
}
</script>

<style scoped>
.page {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.top,
.bottom {
  display: flex;
  gap: 30px;
}

.box {
  border: 2px solid #000;
  padding: 10px;
  width: 100%;
  min-height: 150px;
}

.title {
  font-weight: bold;
  margin-bottom: 10px;
}

.items {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.item {
  border: 2px solid #000;
  padding: 10px;
  cursor: pointer;
}

.item.active {
  background: #000;
  color: #fff;
}
</style>
