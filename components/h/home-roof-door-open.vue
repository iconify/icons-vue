<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eo492bbyy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eo492bbyy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-door-open" /></template>
