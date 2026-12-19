<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/ty-qsq-rp.css';
import '../../css/g/gfk8eid7m.css';
import '../../css/j/jr4-s7bmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ty-qsq-rp"/><path class="gfk8eid7m"/><path class="jr4-s7bmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:path-broken" /></template>
