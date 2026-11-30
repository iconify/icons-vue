<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vftmbtb4a.css';
import '../../css/x/xu5ev5e_g.css';
import '../../css/n/nyeqy1xus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vftmbtb4a"/><path class="xu5ev5e_g"/><path class="nyeqy1xus"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-shield" /></template>
