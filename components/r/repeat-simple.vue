<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/myd48acpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="myd48acpy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:repeat-simple" /></template>
