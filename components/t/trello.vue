<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/llzuyv2uk.css';
import '../../css/d/dniq15w0e.css';
import '../../css/h/h54w2ubhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="llzuyv2uk"/><path class="dniq15w0e"/><path class="h54w2ubhw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:trello" /></template>
