<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sa58qnbfx.css';
import '../../css/m/mlb_91b8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sa58qnbfx"/><path class="mlb_91b8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:android-contrast" /></template>
