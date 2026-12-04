<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8ux6b3ce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o8ux6b3ce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:qris" /></template>
