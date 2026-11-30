<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dg19h8b1l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dg19h8b1l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:optuna-logo" /></template>
