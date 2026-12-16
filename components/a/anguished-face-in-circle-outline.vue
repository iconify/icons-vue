<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jmjpbj5eo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="jmjpbj5eo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:anguished-face-in-circle-outline" /></template>
