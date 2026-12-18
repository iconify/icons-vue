<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d83gk1bbf.css';
import '../../css/w/w5dhffrht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d83gk1bbf"/><path class="w5dhffrht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:stethoscope-contrast" /></template>
