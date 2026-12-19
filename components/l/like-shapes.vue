<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/ks7h6h1mk.css';
import '../../css/t/t7zcqfbak.css';
import '../../css/m/mtcbmcb5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="ks7h6h1mk"/><path class="t7zcqfbak"/><path class="mtcbmcb5q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-shapes" /></template>
