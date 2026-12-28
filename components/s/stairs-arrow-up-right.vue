<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qc8s2rbsd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qc8s2rbsd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stairs-arrow-up-right" /></template>
