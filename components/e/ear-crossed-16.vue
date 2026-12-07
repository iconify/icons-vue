<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ru1sz1pwr.css';
import '../../css/o/oz2lvh4je.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ru1sz1pwr"/><path class="oz2lvh4je"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:ear-crossed-16" /></template>
