<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/du5ws7azq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du5ws7azq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:yara" /></template>
