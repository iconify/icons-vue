<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ylumm9bma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ylumm9bma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-square-l" /></template>
