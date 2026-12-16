<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wj41i2poh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wj41i2poh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:3d-printer" /></template>
