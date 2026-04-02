<template>
  <div class="project" >
    <div class="flexing">
      <div>
        <h3 @click="showDetails = !showDetails">{{ project.name }}</h3>
      </div>
      <div>
        <span class="material-icons md-18">delete</span>
        <span class="material-icons md-18">edit</span>
        <span class="material-icons md-18">done</span>
      </div>
    </div>
    
    <p v-if="showDetails">{{ project.description }}</p>
    
  </div>
</template>

<script>
export default {
  props: ["project"],
  data() {
    return{
        showDetails: false
    }
  }
};
</script>

<style>
.project {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
  background-color: #f2f2f2;
  border-left: 5px solid green;
  border-radius: 15px;
}
h1{
    color: indigo;
}
h3{
    color: indigo;
    cursor: pointer;
}
.flexing{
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
    color: green;
}
</style>