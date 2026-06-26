<template>
  <div class="page-head">
    <p class="page-title">{{ props.title }}</p>
    <div class="action-btn">
        <slot name="buttons"></slot>
    </div>
  </div>
</template>
<script setup>
const props = defineProps({
    title: {
        type: String,
        default: '页面标题'
    }
})
</script>
<style lang="scss" scoped>
.page-head{
  margin-bottom: 20px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding:0 15px;
  background:white;
  box-shadow:0 1px 4px rgba(0,21,41,0.08);
  border-bottom: 1px solid #e5e7ed;
  .page-title{
    margin-left: 20px;
    font-size:26px;
    font-weight: bold;
    color: #1f2937;
  }
}
</style>
