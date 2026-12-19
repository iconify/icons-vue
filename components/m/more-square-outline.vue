<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/m/mi1gi_bal.css';
import '../../css/n/nl9934biv.css';
import '../../css/y/y09-suyil.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="mi1gi_bal"/><path class="nl9934biv"/><path class="y09-suyil"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-square-outline" /></template>
