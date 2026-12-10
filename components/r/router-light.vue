<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5k0x6b4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y5k0x6b4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:router-light" /></template>
