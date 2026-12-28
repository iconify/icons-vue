<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy5-bnb4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oy5-bnb4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:lighthouse" /></template>
