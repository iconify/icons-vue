<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/ds82b8bqo.css';
import '../../css/t/ti6wvubrh.css';
import '../../css/h/hprujvbjf.css';
import '../../css/y/y8m2fyrdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ds82b8bqo"/><path class="ti6wvubrh"/><path class="hprujvbjf"/><path class="y8m2fyrdd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:exclamation-mark-duotone" /></template>
