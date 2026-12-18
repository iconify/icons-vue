<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnr803-jf.css';
import '../../css/o/owhquoecx.css';
import '../../css/u/um1d1qbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnr803-jf"/><path class="owhquoecx"/><path class="um1d1qbjl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:folder-search" /></template>
