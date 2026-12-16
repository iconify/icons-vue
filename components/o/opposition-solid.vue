<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-wg_vo6e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u-wg_vo6e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:opposition-solid" /></template>
