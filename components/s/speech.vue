<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cn3jfg8bs.css';
import '../../css/d/dnkxjgcjz.css';
import '../../css/k/kp8wq3b8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cn3jfg8bs"/><path class="dnkxjgcjz"/><path class="kp8wq3b8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:speech" /></template>
