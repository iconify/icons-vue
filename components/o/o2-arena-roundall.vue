<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on9tyrb_y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="on9tyrb_y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:o2-arena-roundall" /></template>
