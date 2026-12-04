<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ltay7fblz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ltay7fblz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:openvsx" /></template>
