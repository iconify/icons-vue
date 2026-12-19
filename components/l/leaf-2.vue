<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vx53v_b4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vx53v_b4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:leaf-2" /></template>
