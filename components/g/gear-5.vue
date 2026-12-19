<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/htwl5bbfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="htwl5bbfz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-5" /></template>
