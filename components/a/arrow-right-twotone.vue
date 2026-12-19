<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0tybsb3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g0tybsb3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-right-twotone" /></template>
