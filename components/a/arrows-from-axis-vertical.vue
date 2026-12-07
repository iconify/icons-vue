<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/td_6subsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="td_6subsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:arrows-from-axis-vertical" /></template>
