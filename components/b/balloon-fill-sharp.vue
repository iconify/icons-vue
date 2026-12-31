<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-fqq5q4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:balloon-fill-sharp" /></template>
<style>
.w-fqq5q4y {
  fill: currentColor;
  d: path("M12.875 17.938c-.142.504-.414.95-.758 1.341q-.198.22-.41.428c-.182.183-.403.398-.537.62A1.3 1.3 0 0 0 11 21a1 1 0 0 1-2 0c0-.889.305-1.624.883-2.279c.261-.296.561-.556.811-.861C6.874 17.011 5 12.569 5 9a7 7 0 1 1 14 0c-.001 3.717-2.033 8.349-6.125 8.938M12 5a1 1 0 0 0 0 2c.533 0 1.039.207 1.414.586c.377.377.588.881.586 1.414a1 1 0 0 0 2 0a3.98 3.98 0 0 0-1.172-2.828A3.98 3.98 0 0 0 12 5");
}

</style>
