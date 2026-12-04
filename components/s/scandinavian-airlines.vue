<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yu_2m13ko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":114,"height":40};
const content = `<path class="ungdsp5 yu_2m13ko"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:scandinavian-airlines" /></template>
