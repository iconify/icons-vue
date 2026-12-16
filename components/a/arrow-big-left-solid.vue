<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/etcqe145b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="etcqe145b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-left-solid" /></template>
