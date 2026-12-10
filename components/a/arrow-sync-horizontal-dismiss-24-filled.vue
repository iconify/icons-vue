<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wt6-z212d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:arrow-sync-horizontal-dismiss-24-filled" /></template>
<style>
.wt6-z212d {
  fill: currentColor;
  d: path("M17.5 12a5.5 5.5 0 1 1 0 11a5.5 5.5 0 0 1 0-11m-10 2a1 1 0 0 1 0 2H6.257a7 7 0 0 0 4.906 2.95c.168.738.463 1.43.86 2.049L12 21a8.98 8.98 0 0 1-7-3.347v.847a1 1 0 0 1-2 0V15a1 1 0 0 1 1-1zm12.354 1.146a.5.5 0 0 0-.707 0L17.5 16.793l-1.646-1.646a.5.5 0 1 0-.707.707l1.646 1.646l-1.646 1.646a.5.5 0 1 0 .707.707l1.646-1.646l1.646 1.646a.5.5 0 1 0 .707-.707L18.208 17.5l1.646-1.646a.5.5 0 0 0 0-.707M12 3a8.98 8.98 0 0 1 7 3.346V5.5a1 1 0 0 1 2 0V9a1 1 0 0 1-1 1h-3.5a1 1 0 0 1 0-2h1.242A6.99 6.99 0 0 0 12 5a7 7 0 0 0-6.929 6.003C4.993 11.55 4.552 12 4 12s-1.005-.45-.945-.998C3.552 6.502 7.367 3 12 3");
}

</style>
