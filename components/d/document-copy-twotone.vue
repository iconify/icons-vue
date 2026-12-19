<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/umiyr4-1v.css';
import '../../css/a/azo_sacna.css';
import '../../css/b/bxsm9wxzc.css';
import '../../css/g/glwkzrbxi.css';
import '../../css/v/vve7qgfdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="umiyr4-1v"/><path class="azo_sacna"/><path class="bxsm9wxzc"/><path class="glwkzrbxi"/><path class="vve7qgfdt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-copy-twotone" /></template>
