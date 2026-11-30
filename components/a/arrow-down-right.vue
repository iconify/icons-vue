<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbl4tcahp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbl4tcahp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down-right" /></template>
