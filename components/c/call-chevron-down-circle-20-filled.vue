<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="iukg4f35r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:call-chevron-down-circle-20-filled" /></template>
<style>
.iukg4f35r {
  fill: currentColor;
  d: path("M4.5 11a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m3.49-8.932a2 2 0 0 1 2.327.946l.075.149l.66 1.471a2.5 2.5 0 0 1-.442 2.717l-.131.133l-1.044.974c-.187.177-.047.866.633 2.043c.612 1.06 1.11 1.556 1.355 1.584l.043-.001l.053-.01l2.05-.627a1.5 1.5 0 0 1 1.564.441l.092.116l1.356 1.88a2 2 0 0 1-.124 2.496l-.122.126l-.543.514a3.5 3.5 0 0 1-3.715.705q-1.112-.45-2.15-1.34Q10 15.95 10 15.5a5.5 5.5 0 0 0-4.347-5.378C4.89 8.28 4.607 6.619 4.82 5.137a3.5 3.5 0 0 1 2.262-2.789l.192-.064zm-.637 12.078a.5.5 0 0 0-.707 0L4.5 16.293l-2.146-2.147a.5.5 0 0 0-.708.707l2.5 2.5a.5.5 0 0 0 .707 0l2.5-2.5a.5.5 0 0 0 0-.707");
}

</style>
