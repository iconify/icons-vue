<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bqi6nnbzt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bqi6nnbzt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:owl" /></template>
