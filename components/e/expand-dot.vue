<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ues1nexzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ues1nexzi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-dot" /></template>
