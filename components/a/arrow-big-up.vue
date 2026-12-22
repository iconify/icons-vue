<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_m2kwivr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_m2kwivr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:arrow-big-up" /></template>
