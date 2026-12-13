<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vr3i-kbyh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vr3i-kbyh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chart-line" /></template>
