<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_e62y_xj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_e62y_xj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-left-bar-5" /></template>
