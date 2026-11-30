<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uj0k7jkdr.css';
import '../../css/j/j-hx2w-si.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uj0k7jkdr"/><path class="uj0k7jkdr"/><path class="j-hx2w-si"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:captions-duotone" /></template>
