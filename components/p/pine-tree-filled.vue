<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/orrvg8v6r.css';
import '../../css/z/zwgl8fabc.css';
import '../../css/z/z-g8vslsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="orrvg8v6r"/><path class="zwgl8fabc"/><path class="z-g8vslsa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pine-tree-filled" /></template>
