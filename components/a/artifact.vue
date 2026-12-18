<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lswkt8bim.css';
import '../../css/y/yqh1gkbst.css';
import '../../css/j/jnnvzoluj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lswkt8bim"/><path class="yqh1gkbst"/><line x1="12" x2="12" y1="9" y2="14.5"/><path class="jnnvzoluj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:artifact" /></template>
