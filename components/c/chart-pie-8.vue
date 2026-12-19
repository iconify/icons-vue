<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t9zo_hbkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t9zo_hbkn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-8" /></template>
