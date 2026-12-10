<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4pftouuq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p4pftouuq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-heart-light" /></template>
