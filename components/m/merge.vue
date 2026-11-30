<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mh25sccbi.css';
import '../../css/a/aqhngjluo.css';
import '../../css/u/u_3vuqk7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mh25sccbi"/><path class="aqhngjluo"/><path class="u_3vuqk7x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:merge" /></template>
