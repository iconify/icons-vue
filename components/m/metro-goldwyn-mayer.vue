<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ht_dw17_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":615.286,"height":149.225};
const content = `<path class="ht_dw17_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:metro-goldwyn-mayer" /></template>
