<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e79pebcnv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e79pebcnv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-ccw-2" /></template>
