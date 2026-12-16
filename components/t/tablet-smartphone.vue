<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/q/qxm1hldmd.css';
import '../../css/i/irzr7pblm.css';
import '../../css/m/m10ogw7nc.css';
import '../../css/g/g7me8du6j.css';
import '../../css/z/zvp8orrwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="qxm1hldmd wm-shadow"/><path class="irzr7pblm wm-shadow"/><path class="m10ogw7nc"/><path class="g7me8du6j"/><path class="zvp8orrwy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:tablet-smartphone" /></template>
