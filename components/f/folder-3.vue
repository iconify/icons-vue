<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipvecybcu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ipvecybcu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-3" /></template>
