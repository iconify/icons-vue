<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h07cm_b6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h07cm_b6p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-highlight-row" /></template>
