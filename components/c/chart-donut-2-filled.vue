<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jxdz75ibl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jxdz75ibl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-donut-2-filled" /></template>
