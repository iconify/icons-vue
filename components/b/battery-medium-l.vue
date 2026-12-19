<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t3udrv1si.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t3udrv1si"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-medium-l" /></template>
