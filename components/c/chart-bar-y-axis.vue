<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7jh4nblp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y7jh4nblp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-bar-y-axis" /></template>
