<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gbdm4v3in.css';
import '../../css/g/gepcyh6no.css';
import '../../css/t/td9izue3p.css';
import '../../css/z/z6lc7cbhb.css';
import '../../css/q/qa1zkgv2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gbdm4v3in"/><path class="gepcyh6no"/><path class="td9izue3p"/><path class="z6lc7cbhb"/><path class="qa1zkgv2x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clock-plus-duotone" /></template>
