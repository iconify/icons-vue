<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qysxunbov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qysxunbov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-6" /></template>
