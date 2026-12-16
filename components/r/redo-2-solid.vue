<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i80uakbhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i80uakbhg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:redo-2-solid" /></template>
