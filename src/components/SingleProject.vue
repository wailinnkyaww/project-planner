<template>
  <div class="project" :class="{ complete: project.completed }">
    <div class="flexing">
      <div>
        <h3 @click="showDetails = !showDetails">{{ project.name }}</h3>
      </div>
      <div>
        <span class="material-icons md-18" @click="deleteProject">delete</span>
        <router-link :to="'/edit-project/' + project.id">
          <span class="material-icons md-18" >edit</span>
        </router-link>
        <span v-if="project.completed" class="material-icons md-18" @click="completeProject">done</span>
        <span v-if="!project.completed" class="material-icons md-18" @click="completeProject">close</span>
      </div>
    </div>

    <p v-if="showDetails">{{ project.description }}</p>
  </div>
</template>

<script>
export default {
  props: ["project"],
  data() {
    return {
      showDetails: false,
      api: "http://localhost:3000/projects/",
    };
  },
  methods: {
    deleteProject() {
      let deleteUrl = this.api + this.project.id;
      fetch(deleteUrl, { method: "DELETE" })
        .then(() => {
          this.$emit("delete", this.project.id);
        })
        .catch((e) => {
          console.log(e);
        });
    },

    editProject() {},

    completeProject() {
      let updateUrl = this.api + this.project.id;
      fetch(updateUrl, {
        method: "PATCH",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          completed: !this.project.completed,
        }),
      })
        .then(() => {
          this.$emit('completed', this.project.id);
        })
        .catch((e) => {
          console.log(e);
        });
    },
  },
};
</script>

<style>
.project {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
  background-color: #f2f2f2;
  border-left: 10px solid red;
  border-radius: 15px;
}
.complete {
  border-left: 11px solid green;
}
h1 {
  color: indigo;
}
h3 {
  color: indigo;
  cursor: pointer;
}
.flexing {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
span {
  cursor: pointer;
  margin-left: 10px;
  cursor: pointer;
}
span:hover {
  color: black;
}
</style>