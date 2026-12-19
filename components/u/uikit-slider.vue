<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d17_v_iqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d17_v_iqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-slider" /></template>
