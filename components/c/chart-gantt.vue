<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bankgebsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bankgebsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-gantt" /></template>
