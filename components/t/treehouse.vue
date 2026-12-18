<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/almid5aww.css';
import '../../css/j/j8on8ybdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="almid5aww"/><line x1="3.5" x2="20.5" y1="14.5" y2="14.5"/><path class="j8on8ybdy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:treehouse" /></template>
