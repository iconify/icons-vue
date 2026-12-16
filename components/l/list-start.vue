<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/i/irx1zob2f.css';
import '../../css/y/yx521xjxm.css';
import '../../css/n/nrn65051i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="irx1zob2f wm-shadow"/><path class="wm-shadow yx521xjxm"/><path class="nrn65051i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:list-start" /></template>
