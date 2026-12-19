<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw1dnsbaa.css';
import '../../css/s/sl60t0j2f.css';
import '../../css/q/qufhu4tsn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw1dnsbaa"/><path class="sl60t0j2f"/><path class="qufhu4tsn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:level-twotone" /></template>
