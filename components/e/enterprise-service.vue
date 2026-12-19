<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mz-mxt0ip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mz-mxt0ip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:enterprise-service" /></template>
