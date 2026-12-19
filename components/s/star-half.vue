<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9bb0hbag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9bb0hbag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-half" /></template>
