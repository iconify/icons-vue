<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/du3du98tk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du3du98tk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-8" /></template>
