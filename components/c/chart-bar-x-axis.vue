<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vzqn5obys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vzqn5obys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-bar-x-axis" /></template>
