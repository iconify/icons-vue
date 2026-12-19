<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hmga3l1ow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hmga3l1ow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:trush-square-bold" /></template>
