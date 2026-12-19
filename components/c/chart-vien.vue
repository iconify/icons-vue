<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9eh3h83l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9eh3h83l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-vien" /></template>
