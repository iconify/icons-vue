<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dte_bwbjx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dte_bwbjx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:layout-dashboard" /></template>
