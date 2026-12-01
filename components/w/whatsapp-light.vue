<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-uuksb5b.css';
import '../../css/u/ud73-wbfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":720,"height":720};
const content = `<path class="m-uuksb5b"/><path class="cls-1 ud73-wbfy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:whatsapp-light" /></template>
