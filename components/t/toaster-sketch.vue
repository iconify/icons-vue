<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/od4-jnb3a.css';
import '../../css/c/c5ajlybkp.css';
import '../../css/u/uf4_fzbxn.css';
import '../../css/c/ccytbdcfn.css';
import '../../css/r/r0zi01lzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="od4-jnb3a"/><path class="c5ajlybkp wm-a"/><path class="uf4_fzbxn wm-k"/><path class="ccytbdcfn wm-a"/><path class="r0zi01lzd wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toaster-sketch" /></template>
