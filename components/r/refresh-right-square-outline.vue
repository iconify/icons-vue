<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/f/f0dv5lq2s.css';
import '../../css/j/j_2nn1bfh.css';
import '../../css/a/af5fhj5qw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="f0dv5lq2s"/><path class="j_2nn1bfh"/><path class="af5fhj5qw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-right-square-outline" /></template>
