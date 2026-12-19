<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/onyz4me-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onyz4me-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:copper-coins" /></template>
