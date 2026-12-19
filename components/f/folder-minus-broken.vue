<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/s/si2my2j-s.css';
import '../../css/z/zh8nijl8a.css';
import '../../css/t/tljhglbsn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="si2my2j-s"/><path class="zh8nijl8a"/><path class="tljhglbsn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:folder-minus-broken" /></template>
