<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g8_id1fgn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="g8_id1fgn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:gift-card-bold" /></template>
