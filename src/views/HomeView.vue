<template>
  <div class="home">
    <h1>Hello World</h1>
    <div v-for="project in projects" :key="project.id">
      <SingleProject :project="project"></SingleProject>
    </div>
  </div>
</template>

<script>
import SingleProject from '@/components/SingleProject.vue';

export default {
  name: "HomeView",
  data() {
    return {
      projects: []
    };
  },
  components: {
    SingleProject
  },

  mounted() {
    fetch("http://localhost:3000/projects")
      .then((response) => response.json())
      .then((data) => {
        this.projects = data;
      })
      .catch((error) => console.error("Error fetching projects:", error));
  },
};
</script>
