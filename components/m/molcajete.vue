<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo0xidoqh.css';
import '../../css/w/w5j6-ob7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fo0xidoqh"/><path class="w5j6-ob7f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:molcajete" /></template>
