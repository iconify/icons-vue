<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nl4os6u8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nl4os6u8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:parallelogram" /></template>
