<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y4m_2rb6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y4m_2rb6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-histogram-solid" /></template>
