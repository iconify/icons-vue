<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x7jv81ysx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="x7jv81ysx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:hourglass-slash-fill" /></template>
