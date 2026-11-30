<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j3gm5rklp.css';
import '../../css/k/ko0bt2g9f.css';
import '../../css/p/p_a0n-5uy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j3gm5rklp"/><path class="ko0bt2g9f"/><path class="j3gm5rklp"/><path class="p_a0n-5uy"/><path class="ko0bt2g9f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:insert-row-duotone" /></template>
