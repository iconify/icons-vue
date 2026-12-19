<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfdm01rzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cfdm01rzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-grouped-column" /></template>
