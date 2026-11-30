<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zvw9qgt4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zvw9qgt4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:thermometer" /></template>
