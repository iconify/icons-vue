<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yz44nobpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yz44nobpx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-right" /></template>
