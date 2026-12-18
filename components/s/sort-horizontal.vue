<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b_-dr6bun.css';
import '../../css/h/hfdshdc-w.css';
import '../../css/s/sm1vf5bij.css';
import '../../css/c/ct885_sei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b_-dr6bun"/><path class="hfdshdc-w"/><path class="sm1vf5bij"/><path class="ct885_sei"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sort-horizontal" /></template>
