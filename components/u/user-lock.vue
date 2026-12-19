<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtn1s4e8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtn1s4e8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-lock" /></template>
