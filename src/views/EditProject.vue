<template>
  <h1>Edit Project</h1>
  <form action="">
    <hr />
    <label for="" @submit="submitProject">Project Name</label>
    <input type="text" name="" id="" v-model="name" />
    <hr />
    <label for="">Project Description</label>
    <input type="text" name="" id="" v-model="description" />
    <hr />
    <button type="submit" @click="submitProject">Update Project</button>
  </form>
</template>

<script>
export default {
  props: ["id"],
  data() {
    return {
      name: "",
      description: "",
    };
  },
  methods: {
    submitProject() {
      fetch("http://localhost:3000/projects/" + this.id, {
        method: "PUT",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          name: this.name,
          description: this.description,
          completed: false,
          status: "In Progress",
        }),
      })
        .then((res) => res.json())
        .then((data) => {
          this.$router.push("/");
        });
    },
  },
  mounted() {
    fetch("http://localhost:3000/projects/" + this.id)
      .then((res) => res.json())
      .then((data) => {
        this.name = data.name;
        this.description = data.description;
        console.log(data);
      });
  },
};
</script>

<style>
</style>