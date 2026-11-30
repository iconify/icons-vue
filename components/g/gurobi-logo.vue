<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tw4bw8x2b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tw4bw8x2b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gurobi-logo" /></template>
