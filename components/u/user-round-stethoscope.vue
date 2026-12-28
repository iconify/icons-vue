<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ev0s8q7ew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ev0s8q7ew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-stethoscope" /></template>
