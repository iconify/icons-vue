<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g18a2mbmd.css';
import '../../css/j/jak4b-b5c.css';
import '../../css/u/ui_k-7b0d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g18a2mbmd"/><path class="jak4b-b5c wm-a"/><path class="ui_k-7b0d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lamp-floor-duo" /></template>
