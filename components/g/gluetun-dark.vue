<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfuc8x-4y.css';
import '../../css/y/ybdv5pk5z.css';
import '../../css/x/xv_prcb9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pfuc8x-4y"/><path class="ybdv5pk5z"/><path class="xv_prcb9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:gluetun-dark" /></template>
