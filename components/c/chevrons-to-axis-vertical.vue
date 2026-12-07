<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d6e736f_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d6e736f_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-to-axis-vertical" /></template>
