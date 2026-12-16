<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/k/k1s83clyc.css';
import '../../css/f/f22o3bcfn.css';
import '../../css/j/j8_g5b2wh.css';
import '../../css/d/d8tpkcbic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="k1s83clyc wm-deco"/><path class="f22o3bcfn wm-deco"/><circle class="j8_g5b2wh wm-k"/><path class="d8tpkcbic wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-dancing-blueprint" /></template>
