<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0vuet89i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":69,"height":56};
const content = `<path class="f0vuet89i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:attio-dark" /></template>
