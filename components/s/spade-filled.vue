<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nwu5wjl0a.css';
import '../../css/j/j-lor0z4c.css';
import '../../css/o/oiu-3i4pj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nwu5wjl0a"/><path class="j-lor0z4c"/><path class="oiu-3i4pj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spade-filled" /></template>
