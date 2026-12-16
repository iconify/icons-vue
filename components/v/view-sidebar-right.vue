<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tiw44op1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tiw44op1q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:view-sidebar-right" /></template>
