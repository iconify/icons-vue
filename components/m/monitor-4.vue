<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8v5odbnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m8v5odbnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:monitor-4" /></template>
