<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/prx551bsr.css';
import '../../css/u/u9cmk3bqt.css';
import '../../css/x/xj34s6hry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="prx551bsr"/><path class="u9cmk3bqt"/><path class="xj34s6hry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:user-minus-2" /></template>
