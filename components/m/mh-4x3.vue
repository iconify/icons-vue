<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5vgbcb_s.css';
import '../../css/h/hedzgfzpk.css';
import '../../css/t/t2k7_532k.css';
import '../../css/p/pjiexb_ak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="hedzgfzpk"/><path class="t2k7_532k"/><path class="pjiexb_ak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:mh-4x3" /></template>
