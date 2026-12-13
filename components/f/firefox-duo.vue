<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/je0zxrb-i.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g9lc89qqm.css';
import '../../css/l/l9z65i5xm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="je0zxrb-i secondary"/><g class="dt0cm9dhy primary"><path class="g9lc89qqm"/><path class="l9z65i5xm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:firefox-duo" /></template>
