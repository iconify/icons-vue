<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo5r9ccvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fo5r9ccvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-2" /></template>
