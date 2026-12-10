<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezc3vbq_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ezc3vbq_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-lock-thin" /></template>
