<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qb2xapbrq.css';
import '../../css/m/ms9gh3b_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="qb2xapbrq"/><path class="ms9gh3b_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:oh-my-cpa-dark" /></template>
