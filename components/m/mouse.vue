<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/w/woyu1vbgx.css';
import '../../css/v/v4ipj5bxi.css';
import '../../css/k/kslc2ub3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="woyu1vbgx"/><path class="v4ipj5bxi"/><path class="kslc2ub3l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mouse" /></template>
