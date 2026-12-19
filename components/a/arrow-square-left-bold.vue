<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfp1m_unf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfp1m_unf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-square-left-bold" /></template>
