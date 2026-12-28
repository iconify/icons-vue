<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehv8ifbns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ehv8ifbns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:glinr" /></template>
