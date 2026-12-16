<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r70pcccyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1251.74,"height":754.67};
const content = `<path class="r70pcccyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:docker-light" /></template>
