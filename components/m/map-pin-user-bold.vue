<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q0-e33j_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="q0-e33j_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-user-bold" /></template>
