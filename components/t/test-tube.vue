<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vx_sn-blk.css';
import '../../css/z/zpti6s6yd.css';
import '../../css/f/fk638obld.css';
import '../../css/z/zh8zxtfuc.css';
import '../../css/s/sdxagd7ag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vx_sn-blk"/><path class="zpti6s6yd"/><path class="fk638obld"/><path class="zh8zxtfuc"/><path class="sdxagd7ag"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:test-tube" /></template>
