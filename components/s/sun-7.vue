<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h8230abga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h8230abga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-7" /></template>
