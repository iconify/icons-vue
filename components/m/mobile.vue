<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/h/hrwr-sbdo.css';
import '../../css/t/t4c2o3bgs.css';
import '../../css/g/gf1vb61wm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="hrwr-sbdo"/><path class="t4c2o3bgs"/><path class="gf1vb61wm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mobile" /></template>
