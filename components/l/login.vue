<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zd121zbxv.css';
import '../../css/z/zi7jbyu4f.css';
import '../../css/j/jo7at5bmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zd121zbxv"/><path class="zi7jbyu4f"/><path class="jo7at5bmp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:login" /></template>
