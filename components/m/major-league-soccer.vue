<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmg5npomu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":206.743,"height":38.483};
const content = `<path class="wmg5npomu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:major-league-soccer" /></template>
