<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqm96hbpl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yqm96hbpl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ghosting-dark" /></template>
