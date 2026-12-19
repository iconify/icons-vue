<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ed4joi4mr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ed4joi4mr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-close" /></template>
