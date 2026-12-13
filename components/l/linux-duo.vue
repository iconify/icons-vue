<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jy24-cc2f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/advz55bqi.css';
import '../../css/n/n22oisb3y.css';
import '../../css/a/aw531p6wm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jy24-cc2f secondary"/><g class="dt0cm9dhy primary"><path class="advz55bqi"/><path class="n22oisb3y"/><path class="aw531p6wm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:linux-duo" /></template>
