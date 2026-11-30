<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x64w0obso.css';
import '../../css/s/sfje7nwev.css';
import '../../css/m/mh25sccbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x64w0obso"/><path class="sfje7nwev"/><path class="mh25sccbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-vertical" /></template>
