<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hiy5hfs4d.css';
import '../../css/c/co8lk6u_k.css';
import '../../css/p/p6zr313sn.css';
import '../../css/l/l786bubhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hiy5hfs4d"/><path class="co8lk6u_k wm-a"/><path class="p6zr313sn wm-k"/><path class="l786bubhu wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:mic-2-sketch" /></template>
