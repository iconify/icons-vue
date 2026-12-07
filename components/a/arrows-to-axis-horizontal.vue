<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mz1u8onbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mz1u8onbg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:arrows-to-axis-horizontal" /></template>
