<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fhepc_bah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fhepc_bah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:element-earth" /></template>
