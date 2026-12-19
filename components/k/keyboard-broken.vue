<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_9gb-b4h.css';
import '../../css/f/fgvao7xzl.css';
import '../../css/b/bd6pzesht.css';
import '../../css/v/v1mu9safc.css';
import '../../css/z/zr2wsub6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w_9gb-b4h"/><path class="fgvao7xzl"/><path class="bd6pzesht"/><path class="v1mu9safc"/><path class="zr2wsub6v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:keyboard-broken" /></template>
