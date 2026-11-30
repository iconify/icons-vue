<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c6cyw1buq.css';
import '../../css/k/ki3biobba.css';
import '../../css/c/cowmgibza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="c6cyw1buq"/><path class="ki3biobba"/><path class="cowmgibza"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:download-filled" /></template>
