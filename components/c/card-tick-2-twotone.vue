<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hzo300btg.css';
import '../../css/y/yukgyyblv.css';
import '../../css/z/zwpmbxwgr.css';
import '../../css/o/ouucciodx.css';
import '../../css/h/h5vbyi45t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hzo300btg"/><path class="yukgyyblv"/><path class="zwpmbxwgr"/><path class="ouucciodx"/><path class="h5vbyi45t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-tick-2-twotone" /></template>
