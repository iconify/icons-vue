<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uexyv2b-p.css';
import '../../css/z/znj5buq1y.css';
import '../../css/b/b5nr-od8w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uexyv2b-p"/><path class="znj5buq1y"/><path class="b5nr-od8w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:align-objects-left" /></template>
