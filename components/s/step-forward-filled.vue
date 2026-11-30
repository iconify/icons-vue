<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jgff3nlzg.css';
import '../../css/r/r-btnzl1s.css';
import '../../css/a/a4oza3fug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jgff3nlzg"/><path class="r-btnzl1s"/><path class="a4oza3fug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:step-forward-filled" /></template>
