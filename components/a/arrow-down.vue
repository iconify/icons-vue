<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmox2wb1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmox2wb1g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down" /></template>
