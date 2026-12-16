<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="i0kwd0l1v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:lastwave" /></template>
<style>
.i0kwd0l1v {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.722 36.277a2.593 2.593 0 0 1-2.593-2.593V16.119a2.593 2.593 0 1 1 5.186 0v17.565a2.593 2.593 0 0 1-2.593 2.593M19.24 42.5a2.593 2.593 0 0 1-2.592-2.593V8.093a2.593 2.593 0 1 1 5.186 0v31.814A2.593 2.593 0 0 1 19.24 42.5m9.52-3.722a2.593 2.593 0 0 1-2.594-2.593V11a2.593 2.593 0 1 1 5.186 0v25.184a2.593 2.593 0 0 1-2.593 2.593m9.52-3.431a2.593 2.593 0 0 1-2.594-2.593V14.665a2.593 2.593 0 1 1 5.187 0v18.088a2.593 2.593 0 0 1-2.593 2.593");
}

</style>
