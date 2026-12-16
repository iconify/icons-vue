<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gim8v0bkl.css';
import '../../css/p/pcxne641m.css';
import '../../css/x/xcmoc5ezy.css';
import '../../css/y/yjwe5ec4m.css';
import '../../css/o/o_ctfac9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gim8v0bkl wm-k"/><path class="pcxne641m wm-k"/><path class="wm-k xcmoc5ezy"/><path class="wm-k yjwe5ec4m"/><path class="o_ctfac9w wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:iron-duo" /></template>
