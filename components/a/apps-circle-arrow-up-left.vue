<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gjju7srqc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gjju7srqc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-circle-arrow-up-left" /></template>
