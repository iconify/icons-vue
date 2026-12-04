<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e18-ygqji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":69,"height":56};
const content = `<path class="e18-ygqji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:attio-light" /></template>
