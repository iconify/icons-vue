<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/umw-7e67x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="umw-7e67x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-treemap-filled" /></template>
