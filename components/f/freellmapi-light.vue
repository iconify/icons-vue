<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l3p_x4b3s.css';
import '../../css/v/vl_ixubzq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="l3p_x4b3s"/><path class="vl_ixubzq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:freellmapi-light" /></template>
