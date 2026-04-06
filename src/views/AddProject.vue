<template>
  <h1>Add Project</h1>
  <form action="">
    <hr />
    <label for="" @submit="submitProject">Project Name</label>
    <input type="text" name="" id="" v-model="title" />
    <hr />
    <label for="">Project Description</label>
    <input type="text" name="" id="" v-model="details" />
    <hr />
    <button type="submit" @click="submitProject">Add Project</button>
  </form>
</template>

<script>
export default {
  data() {
    return {
      title: "",
      details: "",
    };
  },
  methods: {
    submitProject() {
      fetch("http://localhost:3000/projects", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          name: this.title,
          description: this.details,
          completed: false,
          status: "In Progress",
        }),
      })
        .then((res) => res.json())
        .then((data) => {
          this.$router.push("/");
        })
    },
  },
};
</script>

<style>
</style>