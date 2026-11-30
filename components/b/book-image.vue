<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pr9prub_n.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/g/g4l3scc8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pr9prub_n"/><path class="ot8yzyb7e"/><path class="g4l3scc8i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:book-image" /></template>
