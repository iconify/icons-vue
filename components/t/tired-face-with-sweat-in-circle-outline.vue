<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajg-bobgb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ajg-bobgb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tired-face-with-sweat-in-circle-outline" /></template>
