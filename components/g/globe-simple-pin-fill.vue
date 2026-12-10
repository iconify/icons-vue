<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wky-wlb5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="wky-wlb5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-pin-fill" /></template>
