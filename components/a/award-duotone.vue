<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c9arh1nhy.css';
import '../../css/h/h7nz00b-r.css';
import '../../css/m/mdusx5buj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="c9arh1nhy"/><path class="h7nz00b-r"/><path class="mdusx5buj"/><path class="h7nz00b-r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:award-duotone" /></template>
