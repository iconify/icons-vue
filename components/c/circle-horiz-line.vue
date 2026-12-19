<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rg14tqtmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rg14tqtmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-horiz-line" /></template>
