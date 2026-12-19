<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t0k3dtbnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t0k3dtbnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-arrow-right" /></template>
