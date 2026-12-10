<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtzm61bpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtzm61bpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:brand-stability-ai" /></template>
