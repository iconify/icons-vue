<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o21p_jglu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o21p_jglu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-arrow-down" /></template>
