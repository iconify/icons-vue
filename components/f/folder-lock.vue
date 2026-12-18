<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-mmyxb2y.css';
import '../../css/p/ptjc06t-j.css';
import '../../css/l/lsjvy6ogz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-mmyxb2y"/><path class="ptjc06t-j"/><path class="lsjvy6ogz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:folder-lock" /></template>
