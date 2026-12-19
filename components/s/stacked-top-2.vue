<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tz1vi4cqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tz1vi4cqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-top-2" /></template>
