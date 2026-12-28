<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xr2_4mb8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xr2_4mb8m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jobrat-light" /></template>
