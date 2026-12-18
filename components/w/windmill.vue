<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y15lf_2vw.css';
import '../../css/y/yp9ci1cal.css';
import '../../css/y/yrrh9z9_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y15lf_2vw"/><circle class="yp9ci1cal"/><path class="yrrh9z9_u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:windmill" /></template>
