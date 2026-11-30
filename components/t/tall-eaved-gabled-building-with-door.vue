<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gsqn0sbzu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="gsqn0sbzu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tall-eaved-gabled-building-with-door" /></template>
