<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/q/qoiw5mb4k.css';
import '../../css/c/cg2b5cc6t.css';
import '../../css/o/oc48atbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="qoiw5mb4k"/><path class="cg2b5cc6t"/><path class="oc48atbgu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:mail-love-01" /></template>
