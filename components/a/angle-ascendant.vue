<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tmmz4hv7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tmmz4hv7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:angle-ascendant" /></template>
