<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fw9vmi3mm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fw9vmi3mm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-cw" /></template>
