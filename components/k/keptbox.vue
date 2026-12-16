<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s19eiptpc.css';
import '../../css/z/ztrcj4_qo.css';
import '../../css/q/qyvf5w1lz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="s19eiptpc"/><path class="ztrcj4_qo"/><path class="qyvf5w1lz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:keptbox" /></template>
