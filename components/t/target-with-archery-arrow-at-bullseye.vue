<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynoukoesb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ynoukoesb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:target-with-archery-arrow-at-bullseye" /></template>
