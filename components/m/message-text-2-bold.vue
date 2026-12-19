<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m_y5mv3rx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_y5mv3rx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-text-2-bold" /></template>
