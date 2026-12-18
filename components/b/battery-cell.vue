<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r37myubyc.css';
import '../../css/s/s2doud65t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r37myubyc"/><line x1="7.5" x2="16.5" y1="9" y2="9"/><path class="s2doud65t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:battery-cell" /></template>
