<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o5dr6tbxu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o5dr6tbxu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-ai" /></template>
