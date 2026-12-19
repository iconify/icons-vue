<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pm_b8sbpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pm_b8sbpz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:contrast-3" /></template>
