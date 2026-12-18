<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d5vi1cb-a.css';
import '../../css/g/grmq5105q.css';
import '../../css/a/a0fmm4b-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d5vi1cb-a"/><path class="grmq5105q"/><path class="a0fmm4b-x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:collapse-bottom" /></template>
