<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sb7dunnmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sb7dunnmi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open-2-text" /></template>
