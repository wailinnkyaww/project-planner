<template>
  <div class="home">
    <h1>Hello World</h1>
    <FilterNav @filter-change="current=$event" :current="current"></FilterNav>
    <div v-for="project in filteredProjects" :key="project.id">
      <SingleProject :project="project" @completed="completedProject" @delete="deleteProject"></SingleProject>
    </div>
  </div>
</template>

<script>
import FilterNav from '../components/FilterNav'
import SingleProject from '@/components/SingleProject.vue';

export default {
  name: "HomeView",
  data() {
    return {
      projects: [],
      current:'all'
    };
  },
  methods: {
    deleteProject(projectId) {
      this.projects = this.projects.filter(project => project.id !== projectId);
    },
    completedProject(projectId) {
      const project = this.projects.find(project => project.id === projectId);
      if (project) {
        project.completed = !project.completed;
      }
    }
  },
  components: {
    FilterNav,
    SingleProject
  },
  computed: {
    filteredProjects() {
      if (this.current === 'active') {
        return this.projects.filter(project => !project.completed);
      }
      if (this.current === 'completed') {
        return this.projects.filter(project => project.completed);
      } 
      return this.projects;
    }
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
