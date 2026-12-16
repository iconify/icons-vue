<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v6bd9gbhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6bd9gbhw wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-metal-solid" /></template>
