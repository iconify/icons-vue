<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmo9tlb1w.css';
import '../../css/m/mug8bcccv.css';
import '../../css/z/zbrr10b9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wmo9tlb1w"/><path class="mug8bcccv"/><path class="zbrr10b9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:lychee-light" /></template>
