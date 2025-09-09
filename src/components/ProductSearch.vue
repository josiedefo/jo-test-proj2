<template>
  <div class="search-container">
    <input v-model="query" @keyup.enter="search" placeholder="Enter product name..." class="search-bar" />
    <button @click="search">Search</button>
    <div v-if="loading" class="loading">Searching...</div>
    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="results.length">
      <h2>Results</h2>
      <ul class="results-list">
        <li v-for="item in results" :key="item.id" class="result-item">
          <img :src="item.image" alt="Product image" class="product-image" />
          <div class="product-details">
            <h3>{{ item.name }}</h3>
            <p>Price: {{ item.price }}</p>
            <p>{{ item.description }}</p>
            <a :href="item.url" target="_blank">View on Walmart</a>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductSearch',
  data() {
    return {
      query: '',
      results: [],
      loading: false,
      error: ''
    }
  },
  methods: {
    async search() {
      if (!this.query.trim()) return;
      this.loading = true;
      this.error = '';
      this.results = [];
      try {
  const res = await fetch('http://localhost:3001/api/search?query=' + encodeURIComponent(this.query));
  if (!res.ok) throw new Error('API error');
  const data = await res.json();
  this.results = data.results;
      } catch (e) {
        this.error = 'Failed to fetch product data.';
      } finally {
        this.loading = false;
      }
    }
  }
}
</script>

<style scoped>
.search-container {
  margin-top: 30px;
  text-align: center;
}
.search-bar {
  width: 60%;
  padding: 10px;
  font-size: 1rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}
button {
  padding: 10px 20px;
  margin-left: 10px;
  font-size: 1rem;
  border-radius: 4px;
  border: none;
  background: #42b883;
  color: #fff;
  cursor: pointer;
}
button:hover {
  background: #2c8f6b;
}
.loading {
  margin-top: 20px;
  color: #888;
}
.error {
  margin-top: 20px;
  color: #d00;
}
.results-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}
.result-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  background: #f9f9f9;
  border-radius: 6px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.05);
  padding: 16px;
}
.product-image {
  width: 100px;
  height: 100px;
  object-fit: contain;
  margin-right: 20px;
}
.product-details {
  text-align: left;
}
</style>
