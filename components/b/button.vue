<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fq54zkxly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="fq54zkxly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:button" /></template>
