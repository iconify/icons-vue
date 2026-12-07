<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fne507a6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="fne507a6i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:briefcase-with-pen-nib-bottom-right" /></template>
