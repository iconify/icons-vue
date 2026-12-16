<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wef9bt7mq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wef9bt7mq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:undo-2-solid" /></template>
