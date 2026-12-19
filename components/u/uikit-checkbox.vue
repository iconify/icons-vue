<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aae2e63iz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aae2e63iz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-checkbox" /></template>
