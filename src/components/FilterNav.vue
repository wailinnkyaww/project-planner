<template>
  <nav class="filter-nav">
    <button
      @click="filterProjects('all')"
      :class="{ active: current === 'all' }"
    >
      All
    </button>
    <button
      @click="filterProjects('active')"
      :class="{ active: current === 'active' }"
    >
      Active
    </button>
    <button
      @click="filterProjects('completed')"
      :class="{ active: current === 'completed' }"
    >
      Completed
    </button>
  </nav>
</template>

<script>
export default {
  props: ["current"],
  methods: {
    filterProjects(filter) {
      this.$emit("filter-change", filter);
    },
  },
};
</script>

<style>
.filter-nav {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.filter-nav button {
  padding: 10px 20px;
  border: none;
  background-color: #007bff;
  color: white;
  cursor: pointer;
  border-radius: 5px;
}
button.active {
  border: 3px solid;
  border-bottom-color: #7a0614;
}
</style>