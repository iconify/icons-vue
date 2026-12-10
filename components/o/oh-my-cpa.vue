<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xt2oaobeg.css';
import '../../css/m/mh_4_7b9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xt2oaobeg"/><path class="mh_4_7b9w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:oh-my-cpa" /></template>
