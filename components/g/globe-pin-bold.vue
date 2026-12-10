<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fud34vbpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fud34vbpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-pin-bold" /></template>
